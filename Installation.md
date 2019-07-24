## Basics
**Setup Python environment**

First we need to install the dependencies. Run the following commands:

```bash
git clone https://github.com/INK-USC/AlpacaTag.git
cd AlpacaTag
conda create -n alpaca python==3.6.5
conda activate alpaca
pip install -r requirements.txt
python -m spacy download en
```

Install the server and client.

```bash
cd alpaca_client
python setup.py install
cd ..

# server packaging is not implemented yet.
cd alpaca_server
python setup.py install
cd ..
```

## Frontend (Django, Vue.js)

We need to compile the frontend. Run the following commands:

```bash
cd annotation/AlpacaTag/server
# npm install -g npm  # To install the newest version.
npm install
npm run build
cd ..
```

Next we need to make migration. Run the following command:

```bash
python manage.py migrate
```

Next we need to create a user who can login to the admin site. Run the following command:


```bash
python manage.py createsuperuser
```

Enter your desired username and press enter.

```bash
Username: admin
```

You will then be prompted for your desired email address:

```bash
Email address: admin@example.com
```

The final step is to enter your password. You will be asked to enter your password twice, the second time as a confirmation of the first.

```bash
Password: **********
Password (again): *********
Superuser created successfully.
```

## Start servers

**Start the Model Server**

```bash
cd ../../
cd alpaca_server/alpaca_serving/server
python main.py
```
**Start Django Server**
```bash
python manage.py runserver 0.0.0.0:8000
```