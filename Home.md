# Unit Testing
To run all unit tests:
```bash
python2.7 -m unittest discover -p 'test_*'
```

# Virtual Environment
Create a virtual environment:
```bash
virtualenv venv
```

Enter the virtual environment called venv:
```bash
source venv/bin/activate
```

Exit the virtual environment:
```bash
deactivate
```

# gcloud and App Engine
Initialise gcloud:
```bash
./~/google-cloud-sdk/bin/gcloud init
```

Update the requirements.txt based on pip within the venv:
```bash
pip freeze > requirements.txt
```

Install the requirements into the lib dir
```bash
pip install -t lib -r requirements.txt
```

Run a test server (similar to what will be deployed):
```bash
dev_appserver.py --application=sub-auto app.yaml
```

Access the test application file storage:
```
http://localhost:8000/datastore
```

Deploy application:
```bash
~/google-cloud-sdk/bin/gcloud app deploy
```

GCS Storage:
```
https://console.cloud.google.com/storage/browser/sub-auto.appspot.com;tab=objects?forceOnBucketsSortingFiltering=false&project=sub-auto&prefix=
```

# git Workflow
Pull down changes from remote master:
```bash
git pull
```

Checkout a new branch:
```bash
get checkout -b new-branch-name
```

Make some changes, then commit them:
```bash
git add file1 file2
git commit -m "Short message about changes"
```

Push the branch up to remote:
```bash
git push origin new-branch-name
```
Then a pull request can be started on GitHub.