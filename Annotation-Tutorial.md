## Create annotator accounts
After the [Installation](https://github.com/INK-USC/AlpacaTag/wiki/Installation), we can start both the annotation server and the model server. Make sure you can open the link of the annotation server, say it is `127.0.0.1:8080`.

First, the administrator should log in the user management system (http://127.0.0.1:8080/admin/) with the admin account name and password (you created this before when you installed the framework). 

Then, the admin can add accounts for annotators (with only the permission to annotate sentences) following the guide on the page. 

![](https://i.ibb.co/q0H4K0k/K6hox0-B1d-D8.png)

![](https://i.ibb.co/R2PR4Zb/KEi-XO8c86r-M.png)
## Set up a new project 

### Create Project

The admin then can go to the project management system (http://127.0.0.1:8080/projects/) to create a new project to host the annotation over a corpus. 

![](https://i.ibb.co/pydgHPF/2019-07-23-10-18-45.png)

### Upload Datasets

The admin needs to convert the dataset into CSV or JSON format. Then upload it to the server.

```python
import json
with open('dataset.txt', 'a') as dataset_file:
    for I, sent in enumerate(sentences):
        data = {}
        data['text'] = sent
        data['external_id'] = I
        json.dump(data, dataset_file)
        dataset_file.write('\n')
```

![](https://i.ibb.co/VMt8rgH/2019-07-23-10-23-47.png)

### Define labels

When you first create the project, you need to pre-define the labels first for the online learning.
Online learning needs mappings of words and labels to feature indices at the initial stage

![](https://i.ibb.co/SJN45B8/2019-07-23-10-30-52.png)

## Annotate the sentences with the intelligent recommendations