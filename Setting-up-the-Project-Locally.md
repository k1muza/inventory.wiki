Use the following steps to set up and run the **Inventory Project** locally on your machine. This guide assumes you have **Python 3**, **pip**, and **virtualenv** available.

---

## 1. Check Python Version

```bash
python3 --version
```
Make sure you have Python 3. If not, install or update as needed.

## 2. Install Required System Packages
To ensure your environment is fully set up, install Python’s package manager (pip) and the virtual environment module:

```bash
sudo apt update
sudo apt install python3-pip python3-venv
```

## 3. Clone the Repository

```bash
git clone https://github.com/k1muza/inventory.git
cd inventory
```

## 4. Create a Virtual Environment

```bash
python3 -m venv venv
source venv/bin/activate
```

## 5. Install Dependencies

```bash
pip install -r requirements.txt
```

## 6. Create .env File

```bash
touch .env
```

## 7. Set Environment Variables

```bash
nano .env
```

Add the following environment variables to your `.env` file:

```ini
SECRET_KEY=your-secret-key
DEBUG=True
ALLOWED_HOSTS=127.0.0.1,localhost
DATABASE_URL=sqlite:///db.sqlite3
```

## 8. Run Database Migrations

```bash
python manage.py migrate
```

## 9. Create a Superuser (Admin Account)

```bash
python manage.py createsuperuser
```
Follow the prompts to set up a username, email (optional), and password.

## 10. Start the Development Server

```bash
python manage.py runserver
```

Now, you should be able to access the Inventory Project at http://localhost:8000 in your web browser.

## 11. Run Tests

```bash
pytest -s
```

If the tests pass, you're all set!

## 12. Next Steps

- **Access Admin Panel**: Go to http://127.0.0.1:8000/admin and log in with your superuser credentials.
- **Explore the Code**: Check out the inventory directory and related apps to see the models, views, templates, and more.
- **Adjust Settings**: If you want to use a different database (e.g., PostgreSQL), update the DATABASES section in settings.py accordingly and rerun migrations.

That’s it! You have a local copy of the Inventory Project running and ready for development or experimentation.
