I'll guide you through the step-by-step process of converting a Kubernetes manifest into a Helm chart using helm create as the starting point.

1. Start with helm create
This scaffolds a basic chart structure:

2. Extract Your Manifest Into Templates
Your original db-deployment.yaml:

3. Identify What to Parameterize
Look at hard-coded values and decide which ones should be configurable:

Hard-coded Value	Parameter Name	Default	Reason
postgres:15-alpine	image.repository, image.tag	postgres, 15-alpine	User may want different versions
replicas: 1	replicaCount	1	Scaling across environments
POSTGRES_USER: postgres	credentials.username	postgres	Secrets shouldn't be hardcoded
POSTGRES_PASSWORD: postgres	credentials.password	postgres	Secrets shouldn't be hardcoded
emptyDir: {}	storage.type	emptyDir	Production might need PVC
4. Create values.yaml
Replace hard-coded values with parameterized structure:

5. Templatize templates/deployment.yaml
Replace hard-coded values with Helm template syntax:

6. Templatize templates/service.yaml
7. Update _helpers.tpl
The helpers file defines reusable template functions:

8. Validate and Test
9. Optional: Create Environment-Specific Values
Then install with:

Key Principles
Identify what varies: Replicas, images, resources, storage type
Keep what's stable: Container names, port names, label selectors
Use helpers: Avoid repeating labels/names in every template
Test early: Use helm template before deploying
Version by environment: Separate values files for dev/staging/prod
The chart I built for you follows this exact pattern—each subchart (db, redis, vote, result, worker) went through this same process of extracting parameters and templating manifests.