# Guía de entrega de los 8 puntos

1. Publica este proyecto en un repositorio GitHub público o accesible al evaluador. Entrega `https://github.com/USUARIO/python-cicd-openshift/blob/main/README.md`.
2. Entrega `https://github.com/USUARIO/python-cicd-openshift/blob/main/.github/workflows/workflow.yml`. En Actions verifica que el workflow haya terminado en verde.
3. Entrega `https://github.com/USUARIO/python-cicd-openshift/blob/main/.tekton/tasks.yml`.
4. En OpenShift crea un PVC adecuado para el workspace y captura sus detalles con el nombre `oc-pipelines-console-pvc-details.png`.
5. Desde la pestaña Actions, abre el run exitoso, descarga sus logs con GitHub CLI: `gh run view RUN_ID --log > cicd-github-validate`. El archivo debe reflejar una ejecución auténtica.
6. En OpenShift, crea las Tasks y Pipeline con `oc apply -f .tekton/tasks.yml` y `oc apply -f .tekton/pipeline.yml`; captura la vista de detalles como `oc-pipelines-oc-final.png`.
7. Para ejecutar la pipeline debes proporcionar un workspace con el código fuente. Una opción es clonar el repositorio en el PVC mediante una tarea previa y lanzar un PipelineRun que monte ese PVC. Captura el PipelineRun exitoso como `oc-pipelines-oc-green.png`.
8. Tras desplegar la app en OpenShift, recupera logs reales con `oc logs deployment/python-cicd-app > openshift-app-logs.txt` (ajusta el nombre del deployment).

IMPORTANTE: Los puntos 4, 6, 7 y 8 requieren un clúster OpenShift real; los archivos aquí incluidos no simulan evidencias. El Pipeline actual valida el código pero no realiza el despliegue. Antes de ejecutar en OpenShift, configura acceso, PVC y carga del código fuente.
