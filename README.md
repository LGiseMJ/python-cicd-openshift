# Python CI/CD OpenShift

Proyecto de demostración de CI/CD con Python Flask, GitHub Actions, flake8, nose2, Tekton y OpenShift.

## Ejecutar localmente

```bash
python -m pip install -r requirements-dev.txt
python app.py
```

Visita `http://localhost:8080/health`.

## Validación

```bash
flake8 app.py tests --max-line-length=88
python -m nose2 -v
```

## GitHub Actions

El workflow `.github/workflows/workflow.yml` ejecuta checkout, preparación de Python, instalación de dependencias, lint y pruebas.

## Tekton

`.tekton/tasks.yml` define tareas `python-clean` y `python-test`; `.tekton/pipeline.yml` las ejecuta en secuencia. Para ejecutar la pipeline se necesita un workspace que contenga los archivos del repositorio (por ejemplo, un PVC poblado previamente mediante un TaskRun de clonación). No basta con crear un PVC vacío.

## OpenShift

El Dockerfile permite construir una imagen de la aplicación. La configuración de despliegue y el acceso a un clúster deben realizarse en el entorno real antes de recopilar capturas y logs.
