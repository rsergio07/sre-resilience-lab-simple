# SRE Resilience Lab: Hands-On Chaos Engineering

**Time:** 60 minutes | **Difficulty:** Beginner | **Tools:** Kubernetes, LitmusChaos, Dashboard

---

## What You'll Learn

By the end of this lab, you will:
1. Understand how Kubernetes self-healing works by breaking pods
2. Measure system recovery time (MTTR)
3. Test service availability during failures
4. Automate chaos testing with YAML
5. Validate that your system is actually resilient

**Core Concept:** If you never test failure scenarios, you don't know if your system will survive them. This lab teaches you to break things on purpose so they don't break by accident in production.

---

## Prerequisites

- **Kubernetes cluster** (Minikube, kind, or any K8s)
- **kubectl** installed and configured
- **Helm** v3+
- **60 minutes** of focused time
```bash
# Verify prerequisites
kubectl version --short
helm version --short
```

---

## Lab Setup (5 minutes)

### 1. Deploy Target Application
```bash
# Create namespace
kubectl create namespace chaos-lab

# Deploy a simple nginx application (3 replicas)
kubectl create deployment nginx --image=nginx:latest --replicas=3 -n chaos-lab

# Expose as service
kubectl expose deployment nginx --port=80 --target-port=80 --type=NodePort -n chaos-lab

# Wait for pods to be ready
kubectl wait --for=condition=Ready pods --all -n chaos-lab --timeout=120s

# Verify deployment
kubectl get pods -n chaos-lab -o wide
```

**Expected output:**
```
NAME                     READY   STATUS    RESTARTS   AGE
nginx-xxxxxxxxxx-xxxxx   1/1     Running   0          30s
nginx-xxxxxxxxxx-xxxxx   1/1     Running   0          30s
nginx-xxxxxxxxxx-xxxxx   1/1     Running   0          30s
```

### 2. Install LitmusChaos Operator
```bash
# Add LitmusChaos operator (not the full Portal)
kubectl apply -f https://litmuschaos.github.io/litmus/litmus-operator-v3.0.0.yaml

# Wait for operator to be ready
kubectl wait --for=condition=Ready pods --all -n litmus --timeout=300s

# Verify operator is running
kubectl get pods -n litmus
```

### 3. Install Kubernetes Dashboard (for UI monitoring)
```bash
# Enable dashboard
kubectl apply -f https://raw.githubusercontent.com/kubernetes/dashboard/v2.7.0/aio/deploy/recommended.yaml

# Create admin user for dashboard access
cat <<YAML | kubectl apply -f -
apiVersion: v1
kind: ServiceAccount
metadata:
  name: admin-user
  namespace: kubernetes-dashboard
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: admin-user
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: cluster-admin
subjects:
- kind: ServiceAccount
  name: admin-user
  namespace: kubernetes-dashboard
YAML

# Get access token (save this for later)
kubectl -n kubernetes-dashboard create token admin-user

# Start dashboard proxy in background
kubectl proxy &
```

**Access Dashboard:** http://localhost:8001/api/v1/namespaces/kubernetes-dashboard/services/https:kubernetes-dashboard:/proxy/

Paste the token when prompted.

**Setup complete!** ✅

---

## Exercise 1: Manual Pod Deletion (10 minutes)

**Goal:** Understand Kubernetes self-healing by manually deleting pods and watching recovery.

**Theory:** Kubernetes uses a ReplicaSet controller to maintain desired pod count. When you delete a pod, the controller immediately creates a replacement. This is self-healing in action.

### Step 1: Open Kubernetes Dashboard

1. Navigate to: http://localhost:8001/api/v1/namespaces/kubernetes-dashboard/services/https:kubernetes-dashboard:/proxy/
2. Select namespace: `chaos-lab`
3. Go to **Workloads → Pods**
4. Keep this tab open

### Step 2: Delete a Pod Manually
```bash
# Get pod name
POD_NAME=$(kubectl get pods -n chaos-lab -o jsonpath='{.items[0].metadata.name}')

# Record start time
echo "Deleting pod at: $(date +%H:%M:%S)"

# Delete the pod
kubectl delete pod $POD_NAME -n chaos-lab

# Watch in dashboard: Pod goes Terminating → New pod Pending → Running
```

**In Dashboard:** Watch the pod list. You'll see:
1. Old pod status: `Running` → `Terminating`
2. New pod appears: `Pending` → `ContainerCreating` → `Running`
3. Total time: ~10-20 seconds

### Step 3: Measure Recovery Time
```bash
# Watch pod status changes
kubectl get pods -n chaos-lab -w
```

Press `Ctrl+C` after new pod is `Running`.

**Questions to Answer:**
1. How long did recovery take? (Typical: 10-20 seconds)
2. Were all 3 pods ever running during recovery? (Should be: 2 old + 1 new)
3. Did the service stay available? (Test with: `kubectl port-forward svc/nginx 8080:80 -n chaos-lab` and visit http://localhost:8080)

**Key Insight:** Kubernetes automatically maintains your desired state. You don't need to manually restart failed pods.

---

## Exercise 2: Delete Multiple Pods (10 minutes)

**Goal:** Test what happens when multiple pods fail simultaneously.

**Theory:** With 3 replicas, your service can tolerate losing 1-2 pods. But what if all 3 are deleted at once? Let's find out.

### Step 1: Delete All Pods at Once
```bash
# Delete all nginx pods simultaneously
kubectl delete pods -l app=nginx -n chaos-lab

# Immediately check service availability
for i in {1..10}; do
  STATUS=$(kubectl get pods -n chaos-lab --no-headers | grep -c Running || echo 0)
  echo "$(date +%H:%M:%S) - Running pods: $STATUS/3"
  sleep 2
done
```

**Watch Dashboard:** All three pods terminate simultaneously, then three new pods are created.

### Step 2: Test Service Availability
```bash
# Port forward to service
kubectl port-forward svc/nginx 8080:80 -n chaos-lab &

# Test availability during recovery
for i in {1..20}; do
  HTTP_CODE=$(curl -s -o /dev/null -w "%{http_code}" http://localhost:8080 2>/dev/null || echo "000")
  echo "$(date +%H:%M:%S) - HTTP $HTTP_CODE"
  sleep 1
done

# Stop port-forward
pkill -f "port-forward"
```

**Expected Result:** You'll likely see some `000` errors (connection refused) while all pods are down, then `200` when at least one pod is ready.

**Questions to Answer:**
1. Was there downtime? (Likely yes, ~5-15 seconds)
2. How many pods were running at the lowest point? (0)
3. How long until all 3 pods were healthy? (~20-30 seconds)

**Key Insight:** Simultaneous failures cause brief downtime. In production, you'd use PodDisruptionBudgets to prevent this.

---

## Exercise 3: Automated Pod Deletion with LitmusChaos (10 minutes)

**Goal:** Automate chaos testing using YAML instead of manual kubectl commands.

**Theory:** Manual testing doesn't scale. With LitmusChaos, you define chaos experiments as code (YAML), version control them, and run them repeatedly.

### Step 1: Create Chaos Experiment Files
```bash
# Create directory for chaos experiments
mkdir chaos-experiments

# Create RBAC for chaos experiments
cat > chaos-experiments/rbac.yaml <<YAML
apiVersion: v1
kind: ServiceAccount
metadata:
  name: nginx-chaos-sa
  namespace: chaos-lab
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: nginx-chaos-role
  namespace: chaos-lab
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list", "delete"]
  - apiGroups: ["apps"]
    resources: ["deployments"]
    verbs: ["get", "list"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: nginx-chaos-rb
  namespace: chaos-lab
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: nginx-chaos-role
subjects:
  - kind: ServiceAccount
    name: nginx-chaos-sa
    namespace: chaos-lab
YAML

# Apply RBAC
kubectl apply -f chaos-experiments/rbac.yaml
```

### Step 2: Create Pod Delete Experiment
```bash
cat > chaos-experiments/pod-delete.yaml <<YAML
apiVersion: litmuschaos.io/v1alpha1
kind: ChaosEngine
metadata:
  name: nginx-pod-delete
  namespace: chaos-lab
spec:
  appinfo:
    appns: 'chaos-lab'
    applabel: 'app=nginx'
    appkind: 'deployment'
  chaosServiceAccount: nginx-chaos-sa
  experiments:
    - name: pod-delete
      spec:
        components:
          env:
            - name: TOTAL_CHAOS_DURATION
              value: '30'
            - name: CHAOS_INTERVAL
              value: '10'
            - name: FORCE
              value: 'true'
YAML

# Install pod-delete experiment definition
kubectl apply -f https://hub.litmuschaos.io/api/chaos/3.0.0?file=charts/generic/pod-delete/experiment.yaml -n chaos-lab
```

### Step 3: Run the Chaos Experiment
```bash
# Apply the chaos experiment
kubectl apply -f chaos-experiments/pod-delete.yaml

# Watch in Dashboard: Navigate to chaos-lab namespace and watch pods
# You'll see pods being deleted every 10 seconds for 30 seconds total

# Check experiment status
kubectl get chaosengine -n chaos-lab

# Wait for completion (~40 seconds)
sleep 40

# Check if experiment completed
kubectl get chaosengine nginx-pod-delete -n chaos-lab -o jsonpath='{.status.engineStatus}'
```

**In Dashboard:** Watch pods being deleted and recreated automatically every 10 seconds.

**Questions to Answer:**
1. How many pods were deleted? (Should be ~3 over 30 seconds)
2. Did the experiment complete successfully?
3. Compare this to manual deletion - which is easier to repeat?

**Key Insight:** YAML-based chaos is repeatable, version-controllable, and doesn't require manual intervention.

---

## Exercise 4: CPU Stress Testing (10 minutes)

**Goal:** Test how your application handles resource pressure, not just pod failures.

**Theory:** Production failures aren't always pod crashes. Sometimes pods get overloaded with traffic or resource-intensive tasks. Can your system stay responsive?

### Step 1: Create CPU Stress Experiment
```bash
cat > chaos-experiments/cpu-stress.yaml <<YAML
apiVersion: litmuschaos.io/v1alpha1
kind: ChaosEngine
metadata:
  name: nginx-cpu-stress
  namespace: chaos-lab
spec:
  appinfo:
    appns: 'chaos-lab'
    applabel: 'app=nginx'
    appkind: 'deployment'
  chaosServiceAccount: nginx-chaos-sa
  experiments:
    - name: pod-cpu-hog
      spec:
        components:
          env:
            - name: TOTAL_CHAOS_DURATION
              value: '60'
            - name: CPU_CORES
              value: '1'
            - name: PODS_AFFECTED_PERC
              value: '33'
YAML

# Install cpu-hog experiment
kubectl apply -f https://hub.litmuschaos.io/api/chaos/3.0.0?file=charts/generic/pod-cpu-hog/experiment.yaml -n chaos-lab
```

### Step 2: Monitor Resource Usage
```bash
# Enable metrics-server if not already running
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml

# Wait for metrics-server
sleep 30

# Start CPU stress
kubectl apply -f chaos-experiments/cpu-stress.yaml

# Monitor CPU usage in real-time
watch -n 2 'kubectl top pods -n chaos-lab'
```

**In Dashboard:** Go to **Workloads → Pods**, click on a pod, scroll to **CPU** graph. You'll see one pod's CPU spike to 100%.

### Step 3: Test Service Availability Under Load
```bash
# Port forward in background
kubectl port-forward svc/nginx 8080:80 -n chaos-lab &

# Test responsiveness during CPU stress
for i in {1..30}; do
  START=$(date +%s%N)
  HTTP_CODE=$(curl -s -o /dev/null -w "%{http_code}" http://localhost:8080 2>/dev/null || echo "000")
  END=$(date +%s%N)
  DURATION=$((($END - $START) / 1000000))  # Convert to milliseconds
  echo "$(date +%H:%M:%S) - HTTP $HTTP_CODE - ${DURATION}ms"
  sleep 2
done

# Stop port-forward
pkill -f "port-forward"
```

**Questions to Answer:**
1. Did response time increase during CPU stress?
2. Did any requests fail? (HTTP 000 or 500)
3. Why did the service stay available? (Hint: Only 1 of 3 pods was stressed)

**Key Insight:** With multiple replicas, the service stays available even when some pods are overloaded. Load balancing saves you!

---

## Exercise 5: Measuring Mean Time to Recovery (MTTR) (10 minutes)

**Goal:** Quantify how fast your system recovers from failures.

**Theory:** MTTR (Mean Time to Recovery) is a key SRE metric. If your SLA promises 99.9% uptime, you have ~43 minutes of acceptable downtime per month. Measuring MTTR helps you know if you'll meet your SLA.

### Step 1: Create Timed Chaos Experiment
```bash
cat > chaos-experiments/mttr-test.yaml <<YAML
apiVersion: litmuschaos.io/v1alpha1
kind: ChaosEngine
metadata:
  name: nginx-mttr-test
  namespace: chaos-lab
spec:
  appinfo:
    appns: 'chaos-lab'
    applabel: 'app=nginx'
    appkind: 'deployment'
  chaosServiceAccount: nginx-chaos-sa
  jobCleanUpPolicy: 'retain'
  experiments:
    - name: pod-delete
      spec:
        components:
          env:
            - name: TOTAL_CHAOS_DURATION
              value: '0'  # Single deletion
            - name: FORCE
              value: 'true'
YAML

kubectl apply -f chaos-experiments/mttr-test.yaml
```

### Step 2: Measure Recovery Time
```bash
# Script to measure MTTR
cat > measure-mttr.sh <<'SCRIPT'
#!/bin/bash

echo "Starting MTTR measurement..."
echo "================================"

# Start time
START=$(date +%s)
echo "Chaos started at: $(date +%H:%M:%S)"

# Apply chaos
kubectl apply -f chaos-experiments/mttr-test.yaml > /dev/null 2>&1

# Wait for pod to be deleted
sleep 2

# Poll until all pods are Running again
while true; do
  RUNNING=$(kubectl get pods -n chaos-lab --no-headers | grep -c "Running" || echo 0)
  if [ "$RUNNING" -eq 3 ]; then
    break
  fi
  sleep 0.5
done

# End time
END=$(date +%s)
MTTR=$((END - START))

echo "All pods recovered at: $(date +%H:%M:%S)"
echo "================================"
echo "MTTR: ${MTTR} seconds"
SCRIPT

chmod +x measure-mttr.sh

# Run MTTR measurement 5 times
echo "Running 5 MTTR measurements..."
for i in {1..5}; do
  echo ""
  echo "Test $i:"
  ./measure-mttr.sh
  kubectl delete chaosengine nginx-mttr-test -n chaos-lab > /dev/null 2>&1
  sleep 5
done
```

**Questions to Answer:**
1. What was your average MTTR? (Typical: 8-15 seconds)
2. Was MTTR consistent across tests?
3. What factors might increase MTTR in production? (Image pull time, node resources, network speed)

**Key Insight:** Consistent MTTR gives you confidence in SLA commitments. Wildly variable MTTR indicates problems to investigate.

---

## Exercise 6: Scheduled Chaos with CronJob (10 minutes)

**Goal:** Automate regular resilience testing so you catch regressions before customers do.

**Theory:** One-time chaos tests are useful for learning. Continuous chaos testing is how mature teams build confidence. Schedule weekly chaos to ensure your system stays resilient as it evolves.

### Step 1: Create Chaos CronJob
```bash
cat > chaos-experiments/scheduled-chaos.yaml <<YAML
apiVersion: batch/v1
kind: CronJob
metadata:
  name: weekly-pod-chaos
  namespace: chaos-lab
spec:
  schedule: "0 15 * * 5"  # Every Friday at 3 PM
  jobTemplate:
    spec:
      template:
        spec:
          serviceAccountName: nginx-chaos-sa
          containers:
          - name: kubectl
            image: bitnami/kubectl:latest
            command:
            - /bin/sh
            - -c
            - |
              kubectl apply -f - <<EOF
              apiVersion: litmuschaos.io/v1alpha1
              kind: ChaosEngine
              metadata:
                name: scheduled-chaos-\$(date +%Y%m%d-%H%M%S)
                namespace: chaos-lab
              spec:
                appinfo:
                  appns: 'chaos-lab'
                  applabel: 'app=nginx'
                  appkind: 'deployment'
                chaosServiceAccount: nginx-chaos-sa
                experiments:
                  - name: pod-delete
                    spec:
                      components:
                        env:
                          - name: TOTAL_CHAOS_DURATION
                            value: '30'
                          - name: CHAOS_INTERVAL
                            value: '10'
              EOF
          restartPolicy: OnFailure
YAML

# Apply CronJob
kubectl apply -f chaos-experiments/scheduled-chaos.yaml
```

### Step 2: Test CronJob Manually (Don't Wait for Friday!)
```bash
# Create a job from the CronJob for immediate testing
kubectl create job --from=cronjob/weekly-pod-chaos manual-chaos-test -n chaos-lab

# Watch the job
kubectl get jobs -n chaos-lab -w

# View job logs
kubectl logs -n chaos-lab -l job-name=manual-chaos-test -f

# Check if chaos was applied
kubectl get chaosengine -n chaos-lab
```

**In Dashboard:** Watch pods being deleted by the scheduled job.

### Step 3: Verify Scheduled Chaos
```bash
# Check CronJob schedule
kubectl get cronjob -n chaos-lab

# View upcoming scheduled runs
kubectl get cronjob weekly-pod-chaos -n chaos-lab -o jsonpath='{.spec.schedule}'

# Clean up manual test
kubectl delete job manual-chaos-test -n chaos-lab
```

**Questions to Answer:**
1. When will the next chaos test run? (Every Friday at 3 PM)
2. Why schedule chaos tests? (Catch regressions, maintain confidence)
3. What would you do if scheduled chaos starts failing? (Investigate - your system got less resilient!)

**Key Insight:** Scheduled chaos is like automated testing for resilience. It catches problems before customers experience them.

---

## Lab Cleanup
```bash
# Delete chaos experiments
kubectl delete chaosengine --all -n chaos-lab
kubectl delete cronjob weekly-pod-chaos -n chaos-lab

# Delete application
kubectl delete namespace chaos-lab

# Delete LitmusChaos operator
kubectl delete -f https://litmuschaos.github.io/litmus/litmus-operator-v3.0.0.yaml

# Stop dashboard proxy
pkill -f "kubectl proxy"

# Delete dashboard (optional)
kubectl delete -f https://raw.githubusercontent.com/kubernetes/dashboard/v2.7.0/aio/deploy/recommended.yaml
```

---

## Key Takeaways

After completing this lab, you now understand:

1. **Self-Healing:** Kubernetes automatically replaces failed pods without manual intervention
2. **MTTR:** You can measure how fast your system recovers and use this to make SLA commitments
3. **Resilience ≠ Availability:** Even with self-healing, simultaneous failures cause brief downtime
4. **Load Balancing Saves You:** Multiple replicas keep services available when some pods fail
5. **Chaos as Code:** YAML-based experiments are repeatable, version-controllable, and scalable
6. **Continuous Testing:** Scheduled chaos catches regressions before customers notice

**Next Steps:**
- Test different failure scenarios (network latency, memory pressure, disk fill)
- Implement PodDisruptionBudgets to prevent simultaneous pod deletions
- Add chaos experiments to CI/CD pipelines (test before deploying to production)
- Explore chaos in multi-cluster or multi-cloud environments

---

## Resources

- [LitmusChaos Documentation](https://docs.litmuschaos.io/)
- [Kubernetes Self-Healing](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/)
- [Google SRE Book - Testing for Reliability](https://sre.google/sre-book/testing-reliability/)
- [Principles of Chaos Engineering](https://principlesofchaos.org/)

**Questions?** Review the exercises, experiment with different chaos parameters, and remember: the best way to learn chaos engineering is to break things safely!