# Aniket Kumar — DevOps Portfolio

A responsive static portfolio built with plain HTML, CSS and JavaScript. No framework, build step, or backend is required.

## Before publishing
1. Open `index.html` and replace `YOUR_EMAIL@example.com` with your email.
2. Replace `YOUR-LINKEDIN` and `YOUR-GITHUB` with your profile paths.
3. In the Projects section, replace the sample GitHub links with your real repository URLs and update project descriptions to match completed work.
4. Review the skills and experience wording so every statement accurately reflects your hands-on experience.
5. Optional: add a PDF resume in this folder and add a Resume link in the navigation.

## Test locally
Open `index.html` in a browser. For a local web server, run:
```bash
python3 -m http.server 8000
```
Then visit `http://localhost:8000`.

## Host on Amazon S3 (static website)
1. Create an S3 bucket with a globally unique name.
2. Upload `index.html`, `styles.css`, `script.js`, and the `assets/` folder if you add assets.
3. In the bucket, open **Properties → Static website hosting → Edit**.
4. Enable static website hosting; set index document to `index.html`.
5. For a public S3 website endpoint, configure bucket policy to allow `s3:GetObject` on `arn:aws:s3:::YOUR_BUCKET_NAME/*` and disable the applicable public-access block settings. Only do this for a public website bucket containing public files.
6. Open the S3 website endpoint shown in the Static website hosting section.

### Recommended production setup
For HTTPS and a custom domain, use CloudFront in front of a private S3 bucket (typically with Origin Access Control), plus Route 53 / your DNS provider and an ACM certificate in `us-east-1`. The direct S3 website endpoint is HTTP-only.

## Optional AWS CLI upload
After configuring AWS CLI credentials and choosing your bucket:
```bash
aws s3 sync . s3://YOUR_BUCKET_NAME/ --exclude ".DS_Store" --exclude "README.md"
```
Do not upload secrets, credentials, or private files to the bucket.
