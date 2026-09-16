---
name: deploy-cloudrun
description: Deploy the adk_hello_world agent to Google Cloud Run via cloudrun.sh, after checking the gcloud project and running the tests.
disable-model-invocation: true
---

Deploy `src/agents/adk_hello_world` to Cloud Run. `$ARGUMENTS` may be `key` (Gemini API key) or `vertex` (Vertex AI + ADC); if empty, ask the user which one — both are in use, never assume.

1. Run `make test`. Stop and report if any test fails.
2. Confirm auth: `gcloud auth print-access-token >/dev/null` and show `gcloud config get project`. Ask the user to confirm that project is the deploy target before continuing. If using Vertex, also check `gcloud auth application-default print-access-token >/dev/null`; if it fails tell the user to run `! bash set_adc.sh`.
3. Deploy with the prompt pre-answered (`cloudrun.sh` sources `set_env.sh` itself, which prompts on a TTY). Use `bash` — the script has no shebang and `set_env.sh` needs bash:
   - Vertex: `USE_GEMINI_KEY=n bash ./cloudrun.sh`
   - Key: `USE_GEMINI_KEY=y bash ./cloudrun.sh`
   Use a long timeout (the build takes several minutes).
4. Report the service URL from the output (service `hello-world-agent-service`, region `us-central1`), or the exact error. Common failures: Cloud Run / Cloud Build / Artifact Registry APIs not enabled, or missing IAM on the default compute service account.
