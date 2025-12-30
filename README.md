# disco-lmeval

The purpose of this repository is to showcase how an LM Evalutation Job can be executed by using TrustyAI Model Evaluation in Red Hat OpenShift AI. The job runs a custom task that does not depend on external resources to execute.

## Prerequisites

1. Red Hat OpenShift AI 3.0.
2. Red Hat OpenShift Container Platform 4.20.
3. Running LLM on Red Hat OpenShift AI.
4. LM Evaluation enabled in the DataScienceCluster CR and the RHOAI dashboard.

## Procedure

1. Change `<MODEL_NAME>` and `<MODEL_URL>` in _manifests/model-eval-a.yaml_ and _manifests/model-eval-b.yaml_.
2. Create the ConfigMap at _manifests/eval-cm.yaml_ to register the evaluation task and its steps. Exolore the task, prompots and metrics. To apply the ConfigMap run -

```
$ oc apply -f manifests/eval-cm.yaml
```
3. Create an LMEvalJob that utilizes the above task by creating the manifest at - _manifests/model-eval-a.yaml_ -
```
$ oc apply -f manifests/model-eval-a.yaml
```
4. Observe the Evaluation dashboard _Develop & train -> Evaluations_ -
![](images/eval-dashboard.png)
5. Investigate the results of the task & its metrics -
![](images/eval-a.png)
6. You may further investigate the results by viewing the output in the PVC. To see the output of the task run the next commands - 
```
$ oc debug pod/offline50-chat-airgap-a

$ cat output/<MODEL_NAME>/samples_offline50_<TIMESTAMP>.jsonl
...
{"doc_id": 39, "doc": {"prompt": "Apply a Caesar cipher shift of +3 to the uppercase word HELLO (A->D, B->E, ...).", "target": "KHOOR"}, "target": "KHOOR", "arguments": {"gen_args_0": {"arg_0": ["[{\"role\": \"user\", \"content\": \"Do NOT output any reasoning. Output ONLY the final answer, no extra words.\\nApply a Caesar cipher shift of +3 to the uppercase word HELLO (A->D, B->E, ...).\"}]"], "arg_1": {"until": ["\n"], "max_gen_toks": 32, "temperature": 0.1, "max_tokens": 32}}}, "resps": [["KHOOR"]], "filtered_resps": [["KHOOR"]], "filter": "strip_ws", "metrics": ["exact_match"], "doc_hash": "62d2df4d4ac4126c3bcf62ae6a491ee7665b5b0018adc4f1d3e35ce923adcf64", "prompt_hash": "469226d77d51a8dab24ea9d37557927d14e1478527794434d3854b757cec7ce1", "target_hash": "62180601ba9ab6e7a42dccb1463433d5e2069bcbf42d152d7f231582f5b86f85", "exact_match": 1.0}
...
```
7. You can further test evaluation by running the evaluation job at _manifests/model-eval-b.yaml_ which has a high value set for `temperature` -
```
$ oc apply -f manifests/model-eval-b.yaml
```
8. You can see the output at the dashboard. A more "creative" model performed with lower accuracy -
![](images/eval-b.png)
