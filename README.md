# APPSY Paycheck Privacy Policy

This folder contains a GitHub Pages-ready privacy policy for the Android app
**APPSY Paycheck**, published by **APPSY**.

## Files

- `index.html` - production-ready privacy policy page
- `styles.css` - responsive, modern styling

## Published Values

The policy page is configured with:

- Effective date: `May 11, 2026`
- Support email: `msdmohsine@gmail.com`
- Website: `https://mrmohsine.github.io/appsy-paycheck-privacy/`

## Deploy on GitHub Pages

1. Create a new GitHub repository, for example `appsy-paycheck-privacy`.
2. Upload `index.html` and `styles.css` to the root of that repository.
3. In GitHub, open the repository.
4. Go to `Settings`.
5. Go to `Pages`.
6. Under `Build and deployment`, select `Deploy from a branch`.
7. Select branch `main` and folder `/root`.
8. Click `Save`.
9. Wait for GitHub Pages to publish the site.
10. Your public URL should be:

```text
https://mrmohsine.github.io/appsy-paycheck-privacy/
```

## Add to Google Play Console

1. Open Google Play Console.
2. Select the APPSY Paycheck app.
3. Go to `Policy and programs` or `App content`.
4. Open the `Privacy policy` section.
5. Paste the GitHub Pages URL.
6. Save the changes.

## Microphone Permission Declaration

For `android.permission.RECORD_AUDIO`, use wording similar to:

```text
APPSY Paycheck requests microphone access only when the user chooses to use
voice input or speech transcription features. The microphone is used to capture
the user's spoken input and convert it into text for app functionality, such as
dictating a question or message. The app does not record audio in the
background, does not use microphone data for advertising, and does not sell
audio or transcription data. Users can deny or revoke microphone permission and
continue using the app with manual text input.
```

Keep the Play Console Data safety answers consistent with the published privacy
policy and with the app's actual behavior.
