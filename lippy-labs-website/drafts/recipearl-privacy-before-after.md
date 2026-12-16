# Recipearl privacy wording: before and after (Dec 15, 2026)

Draft branch stage2-c3, not published. Lines starting '<' are BEFORE, '>' are AFTER.

## recipearl/privacy.html

```
< Lippy Tech Labs has no servers and does not receive your recipes. Recipearl does not automatically collect personal information for Lippy Tech Labs. If you contact us for support, we receive only what you choose to send, such as your email address and message. There are no user accounts and no ads.
> Lippy Tech Labs has no servers and does not receive your recipes. Recipearl does not send your recipes or personal information to Lippy Tech Labs. If you contact us for support, we receive only what you choose to send, such as your email address and message. There are no user accounts and no ads.
< The app uses the internet to read recipe websites you choose and to check purchases with Google Play. Google's ML Kit photo text reader sends Google some diagnostic information, and Google's Play Billing component may also send Google technical information (see Read from Photo and Third parties). Recipearl does not upload your recipes.
> The app uses the internet to read recipe websites you choose and to check purchases with Google Play. Google's ML Kit photo text reader collects device and app information, an identifier and usage, performance and diagnostic information and sends it to Google, and Google's Play Billing component may also send Google technical information (see Read from Photo and Third parties). Recipearl does not upload your recipes.
< Like any web browser, this visit lets the website see your internet (IP) address and that a phone browser is visiting. The website handles this under its own privacy policy.
> Like any web browser, this visit lets the website, and services the page uses, see your phone's internet (IP) address and that a phone browser is visiting. The website handles this under its own privacy policy.
< You can share text, an email, a social media post or a photo from another app to Recipearl using Android's Share menu. Recipearl receives only what you chose to share, and you review the recipe before it is saved. If what you share contains a recipe web address, the app reads that page as described in Saving recipes from websites.
> You can share text, an email, a social media post, a web link or a photo from another app to Recipearl using Android's Share menu. Recipearl receives only what you chose to share, and you review the recipe before it is saved.
> 
> Sharing a web link: when what you share is mainly a link to a recipe page, Recipearl visits that website to read the recipe, as described in Saving recipes from websites.
> Sharing recipe text that contains a link: Recipearl keeps the link as the recipe's source, but does not visit it.
> 
< Backup: when you choose Backup, the app saves one file containing all your recipes (including Deleted Recipes), their photos and your shopping list. You choose where to save it, for example your phone's storage or a cloud service such as Google Drive. If you save it to a cloud service, that service's privacy policy applies. The backup file is not encrypted, so keep it somewhere safe.
> Backup: when you choose Backup, the app saves one file containing your recipes and their photos, notes, servings, categories and your own star ratings; recipes in Deleted Recipes; Undo Last Edit information; your shopping list; your meal plans; and your Personal Collections. App settings and your Premium membership are not included (Google Play restores Premium when you reinstall). You choose where to save it, for example your phone's storage or a cloud service such as Google Drive. If you save it to a cloud service, that service's privacy policy applies. The backup file is not encrypted, so keep it somewhere safe.
< ML Kit sends Google usage and performance information, such as device and app details, how long a reading took, and a per-installation identifier, to maintain and improve the reader. Google says this information is sent encrypted and is not shared with third parties. It does not include your photo or its words.
> ML Kit collects and sends Google device and app information (such as your phone model, Android version and app version), an identifier for this installation of the app, and usage, performance and diagnostic information (such as how long a reading took and any errors). Google uses it to maintain and improve ML Kit. Because it includes an identifier, this information is not anonymous. It does not include your photo or the words in it.
> Google's ML Kit data disclosure: developers.google.com/ml-kit/android-data-disclosure
< We do not receive your recipes, and the app does not send us personal information. If you email us, we receive only what you choose to send. We do not sell or rent any information. Recipearl does not include its own advertising, analytics or crash-reporting systems. Google's components may collect technical diagnostic information as described in this policy. The only outside parties involved are Google (for Google Play and the ML Kit text reader, described in Read from Photo) and the ones you choose to use: the recipe websites you save from, the place you save backups to, and the other apps described above. When you read a recipe from a website, Recipearl opens that page like a browser would, so that website (and anything the page itself loads) can see the visit, just as if you opened it in your browser.
> We do not receive your recipes, and the app does not send us personal information. If you email us, we receive only what you choose to send. We do not sell or rent any information. Recipearl does not include its own advertising, analytics or crash-reporting systems. Google's components in the app collect some device, app, identifier, usage and diagnostic information, as described in this policy. The only outside parties involved are Google (for Google Play and the ML Kit text reader, described in Read from Photo) and the ones you choose to use: the recipe websites you save from, the place you save backups to, and the other apps described above. When you read a recipe from a website, Recipearl opens that page like a browser would, so that website (and anything the page itself loads) can see the visit, just as if you opened it in your browser.
```

## recipearl/support.html

```
< Open Backup &amp; Restore and tap Create Backup. This saves one file with all your recipes, photos and your shopping list. Choose a safe place for it, such as Google Drive. The file is not encrypted, so keep it somewhere private.
> Open Backup &amp; Restore and tap Create Backup. This saves one file with your recipes and photos, Deleted Recipes, your shopping list, meal plans, Personal Collections and ratings. App settings and Premium are not included (Google Play restores Premium). Choose a safe place for it, such as Google Drive. The file is not encrypted, so keep it somewhere private.
< Yes. Recipearl has no account, no ads and no tracking, and your recipes stay on your phone. Read the Privacy Policy for details.
> Recipearl has no account and no ads, and your recipes stay on your phone. Google's tools inside the app send Google some device, usage and diagnostic information. Read the Privacy Policy for details.
```

## recipearl/index.html

```
< Google's tools inside the app send Google some technical diagnostic information.
> Google's tools inside the app send Google some device, usage and diagnostic information.
```


## Update Dec 16 (after Recipearl Claude's review)

```
<   Last updated: December 15, 2026
>   Last updated: December 16, 2026
<   Like any web browser, this visit lets the website, and services the page uses, see your phone's internet (IP) address and that a phone browser is visiting. The website handles this under its own privacy policy.
>   Like any web browser, this visit lets the website, and services the page uses, see your phone's internet (IP) address and that a phone browser is visiting. The website may also store cookies or similar data inside Recipearl, as it would in a browser. The website handles this under its own privacy policy.
<   ML Kit collects and sends Google device and app information (such as your phone model, Android version and app version), an identifier for this installation of the app, and usage, performance and diagnostic information (such as how long a reading took and any errors). Google uses it to maintain and improve ML Kit. Because it includes an identifier, this information is not anonymous. It does not include your photo or the words in it.
>   ML Kit collects and sends Google device and app information, an identifier, and usage, performance and diagnostic information. Google describes this in its ML Kit data disclosure (link below). Because it includes an identifier, this information is not anonymous. It does not include your photo or the words in it.
```
