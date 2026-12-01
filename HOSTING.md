# Running Inbox Investigator as a website (Render)

GitHub Pages can only host plain HTML pages, so it can't run this Python program; that is why
https://oemersonlu.github.io/Inbox-Investigator/ shows an error. Render's free plan runs the Flask app
straight from the GitHub repository.

## 1. Add these files to the Inbox-Investigator repository
Upload everything in this folder with **Add file → Upload files**, keeping the folders:

| File | What it does |
|---|---|
| `requirements.txt` (replaces yours) | adds `gunicorn` (the web server Render uses) and pins scikit-learn 1.9.1, the version the model was saved with |
| `.gitignore` (replaces yours) | allows the trained model to be committed |
| `.python-version` (new) | tells Render to use Python 3.13.5 |
| `models/current.json` + `models/logreg-tfidf-20261130-143357.joblib` (new) | the trained model, about 2 MB |

The model was trained the way the paper describes, on the combined Kaggle file (`data/raw/phishing_email1–6.csv`) only.
Training can't happen on Render's free plan: it needs about 1.7 GB of memory and the plan has 512 MB.
Running the model needs about 200 MB.

Nothing in the program's code changes, and `run.bat` on your own PC works as before.

## 2. Create the website on Render
1. Go to render.com, sign up with GitHub, then **New → Web Service**, and pick **Inbox-Investigator**.
2. Settings:
   - **Language:** Python 3
   - **Branch:** main
   - **Build Command:** `pip install -r requirements.txt`
   - **Start Command:** `gunicorn "inbox_investigator.app:create_app()" --workers 1 --threads 4 --timeout 120`
   - **Instance Type:** Free
3. **Environment Variables:** add `PYTHON_VERSION` = `3.13.5` (a backup in case `.python-version` didn't upload).
   Do **not** add `II_STORE_URL` here. That setting is only for the CIS 250 store copy.
4. Click **Deploy Web Service**. When it says **Live**, the link at the top is your website,
   for example `https://inbox-investigator.onrender.com`.

## 3. Check it
Open the link, upload `sample_emails/phishing_paypal.eml` (expect **Likely phishing**), then
`ambiguous_shipping.txt` (expect **Not sure**, which lands in the Review queue).

## Good to know for the presentation
- **Sleep:** the free plan sleeps after 15 minutes without visitors, and the first visit takes about a minute to wake it. Open the link 5 minutes before you present.
- **Shared and temporary history:** History and the Review queue are shared by everyone who uses the link, and are wiped when Render restarts. Use the sample emails, not real ones.
- **Hosting vs. the paper:** the paper's design runs on one user's own PC, so no email ever leaves it. The hosted link is a demo convenience. Say that if asked.

## CIS 250 store copy (InboxInvestigator repository)
Its model was trained on everything in `data/raw`, and it calls the `phishing_paypal.eml` sample legitimate.
Replace it with this one: delete the old `models/logreg-tfidf-20261130-125247.joblib`, upload this folder's
`models/current.json` and `.joblib`, and Render redeploys on its own.
