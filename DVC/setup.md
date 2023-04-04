# How to Initialize DVC

DVC (Data Version Control) is a tool for data science teams that helps to version control data, manage data dependencies, and streamline collaboration.

To start using DVC, you need to initialize a DVC project.

## 1.Install DVC
```pip install dvc[s3]```
or
```pip install -r requirements.txt```

## 2. Add config.local (Already has .dvc folder)
```dvc remote modify --local myremote access_key_id 'access_key'```
```dvc remote modify --local myremote secret_access_key 'secret_key'```

for `access_key` and `secret_key`, please contact the github owner.

## 3. Pull data from S3
```dvc pull```