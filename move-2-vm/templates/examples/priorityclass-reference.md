# FORMATTING REFERENCE ONLY: Controlling Pod Scheduling with PriorityClass

> **Note:** This lab is a pure formatting and instructional tone reference. The topic is Kubernetes/CKA-focused, but you should study the structure, command formatting, step explanation style, and overall flow—not the content. Use this as your blueprint for how to structure labs on *any* topic (Git, Linux, cloud tools, etc.).

---

# Controlling Pod Scheduling with PriorityClass

## Lab Objective

**Learn how to control which workloads schedule first by using Kubernetes PriorityClass.**

In this lab, you will create and apply a PriorityClass to influence Pod scheduling and preemption behavior in a Kubernetes cluster. You will observe how PriorityClass differs from resource-based Quality of Service (QoS) and how it affects scheduling decisions without simulating node failure. This lab is intentionally narrow and exam-focused, covering only what is required to recognize, apply, and verify PriorityClass usage as a Kubernetes administrator. By the end of the lab, you will be able to confidently apply PriorityClass to workloads and reason about scheduling outcomes.

In this lab, you will:
- Create a custom PriorityClass resource
- Apply a PriorityClass to an existing Deployment
- Verify Pod priority using kubectl
- Inspect events related to scheduling and priority
- Distinguish PriorityClass behavior from QoS

This lab ensures you can create, apply, and validate PriorityClass usage in real exam-style scenarios.

## Procedure

1. Create a simple Deployment that will later be modified to use a PriorityClass.

    `student@bchd:~$` `vim web-deploy.yaml`

    ```yaml
    apiVersion: apps/v1
    kind: Deployment
    metadata:
      name: web
    spec:
      replicas: 1
      selector:
        matchLabels:
          app: web
      template:
        metadata:
          labels:
            app: web
        spec:
          containers:
          - name: nginx
            image: nginx:1.25-alpine
    ```

    > Save and exit with `Esc` and then :wq

0. Apply the Deployment. This creates a baseline Deployment with no PriorityClass assigned.

    `student@bchd:~$` `kubectl apply -f web-deploy.yaml`

0. Verify that the Pod is running. The Pod is scheduled using the default priority behavior.

    `student@bchd:~$` `kubectl get pods`

    ```
    NAME                   READY   STATUS    RESTARTS   AGE
    web-6ff8f695b7-ght98   1/1     Running   0          20s
    ```

0. List existing PriorityClasses in the cluster. PriorityClass resources are cluster-scoped and not tied to a namespace.

    `student@bchd:~$` `kubectl get priorityclass`

    ```
    NAME                      VALUE        GLOBAL-DEFAULT   AGE
    system-cluster-critical   2000000000   false            9m19s
    system-node-critical      2000001000   false            9m19s
    ```

0. Before we continue, let's understand what the PriorityClass numbers mean. The `value` is just an integer score that Kubernetes uses to decide which Pods are more important when the scheduler has to make hard choices.

   * A higher number means higher priority. A Pod with priority `2000001000` is considered more important than a Pod with priority `1000`.

   * Kubernetes uses these values for two main reasons:

     * **Scheduling order:** if multiple Pods are waiting to be scheduled and resources are tight, higher-priority Pods are considered first.
     * **Preemption:** if a high-priority Pod cannot be scheduled due to lack of resources, Kubernetes may evict (destroy) lower-priority Pods to make room.

   * The built-in classes `system-cluster-critical` and `system-node-critical` use extremely large values on purpose so core cluster components and node-critical agents (like networking, DNS, kube-proxy, etc.) are favored over normal workloads.

   > The mental model is simple: priority values are a "who gets the last seat" ranking. Higher numbers win, lower numbers get bumped when the cluster is under pressure.

0. Create a custom PriorityClass with a low priority value.

    `student@bchd:~$` `vim low-priority.yaml`

    ```yaml
    apiVersion: scheduling.k8s.io/v1
    kind: PriorityClass
    metadata:
      name: low-priority
    value: 1000
    globalDefault: false
    description: "Low priority workload"
    ```

    > Save and exit with `Esc` and then :wq

0. Apply the PriorityClass. This PriorityClass can now be referenced by Pods and Deployments.

    `student@bchd:~$` `kubectl apply -f low-priority.yaml`

0. Confirm that the PriorityClass exists. Verifying creation is an important exam habit.

    `student@bchd:~$` `kubectl get priorityclass low-priority`

    ```
    NAME           VALUE   GLOBAL-DEFAULT   AGE
    low-priority   1000    false            4s
    ```

0. Edit the Deployment to use the PriorityClass. We'll modify the Pod template so that new Pods inherit the priority we just created.

    `student@bchd:~$` `kubectl edit deployment web`

0. Add the following line under `spec.template.spec`. That should be around line 35:

    ```
    [...]
    spec:
      priorityClassName: low-priority  #<-- ADD THIS
      containers:
    [...]
    ```

    > Save and exit with `Esc` and then :wq

0. Verify that the Deployment rolls out a new Pod. The old Pod is replaced so the new Pod can inherit the PriorityClass.

    `student@bchd:~$` `kubectl get pods`  

    ```
    NAME                   READY   STATUS    RESTARTS   AGE
    web-76846ccfdd-6zbc9   1/1     Running   0          6s
    ```

0. Describe the Pod to confirm the PriorityClass is applied. Look for the Priority section in the output to confirm the assigned value.

    `student@bchd:~$` `kubectl describe pod`  

    ```
    Name:                 web-76846ccfdd-6zbc9
    Namespace:            default
    Priority:             1000
    Priority Class Name:  low-priority
    [...]
    ```

0. Let's use jsonpath to directly display the Pod's priority. This is a useful verification technique when you need to extract specific fields from Kubernetes objects.

    `student@bchd:~$` `kubectl get pod -o jsonpath='{.items[0].metadata.name} {.items[0].spec.priorityClassName}{"\n"}'`

    ```
    web-76846ccfdd-6zbc9 low-priority
    ```

0. Great work! If you can create a PriorityClass and add it to running deployments comfortably, you'll be in excellent shape for the CKA exam. We don't need the resources we made in this lab, so let's clean those up before continuing.

    `student@bchd:~$`

    ```
    kubectl delete deployment web
    kubectl delete priorityclass low-priority
    ```

## Challenges

**🥉 Bronze:** Create a new Deployment named `app` that runs the `nginx:1.25-alpine` image with 2 replicas. Create a custom PriorityClass named `high-priority` with a value of `5000`. Apply the PriorityClass to the `app` Deployment. Verify that both Pods are running and that both have the `high-priority` PriorityClass assigned. Then clean up both resources.

## Conclusion

In this lab, you created and applied Kubernetes PriorityClass resources to control Pod scheduling behavior. You verified PriorityClass usage on running Pods and learned how to distinguish scheduling priority from QoS-based eviction. These skills allow you to reason about workload importance and scheduling outcomes, which is exactly what is expected of a Kubernetes administrator in real-world operations and on the CKA exam.
