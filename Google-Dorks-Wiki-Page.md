Welcome to the GoogleDorks wiki!

This is where I will list all Google Dorks I have found. I will try and not repeat the existing ones @ Google Hacking Database @ https://www.exploit-db.com/google-hacking-database

Let's start

## OSINT for Executive PII Detection
Do not forget to add First Name, Last Name and Company name to the start of every dork.
E.g.
"Michael Jackson" "Moon" site:(rocketreach.co OR hunter.io OR contactout.com OR zoominfo.com OR linkedin.com/in) (intext:"@" OR intext:"email" OR intext:"contact" OR intext:"phone" OR intext:"telefon" OR intext:"teléfono" OR intext:"telefonnummer")


### Personal Information (phone number or mobile phone number)
+ intext:"FirstName LastName" AND (intext:"+1" OR intext:"phone" OR intext:"mobile")

### Email or Phone Number Reconnaissance 1
+ site:(rocketreach.co OR hunter.io OR contactout.com OR zoominfo.com OR linkedin.com/in) (intext:"@" OR intext:"email" OR intext:"contact" OR intext:"phone" OR intext:"telefon" OR intext:"teléfono" OR intext:"telefonnummer")

### Email or Phone Number Reconnaissance 2 (Repository Search)
+ site:(pastebin.com OR paste.ee OR gist.github.com OR ghostbin.com OR leaks.fyi) (intext:"@" OR intext:"email" OR intext:"e-mail" OR intext:"correo" OR intext:"e-posta" OR intext:"telefon" OR intext:"phone" OR intext:"passport" OR intext:"ssn")

### Financial Data Search (Salary, Bank Info, ...)
+ site:(drive.google.com OR docs.google.com OR dropbox.com OR onedrive.live.com) (filetype:pdf OR filetype:docx OR filetype:xlsx) (intext:"salary" OR intext:"net worth" OR intext:"compensation" OR intext:"maas" OR intext:"ücret" OR intext:"gelir" OR intext:"bank" OR intext:"IBAN")

### Personal Data (Family status, etc...)
+ site:(familysearch.org OR ancestry.com OR myheritage.com OR findagrave.com OR genealogy sites) (intext:"spouse" OR intext:"wife" OR intext:"husband" OR intext:"married" OR intext:"children" OR intext:"child" OR intext:"son" OR intext:"daughter" OR intext:"çocuk")

### Compromised Credentials, Leaked Data, PII (Passport, Social Security Number, etc...)
+ site:(pastebin.com OR int3x.io OR darksearch.io OR leaks.fyi OR reddit.com/r/Leaks) (intext:"leak" OR intext:"dump" OR intext:"compromised" OR intext:"password" OR intext:"credentials" OR intext:"ssn" OR intext:"passport")

### PII (Date of Birth)
+ (intext:"date of birth" OR intext:"dob" OR intext:"doğum tarihi" OR intext:"fecha de nacimiento" OR intext:"date de naissance" OR intext:"geburtsdatum") (intext:"birth" OR intext:"born")

### PII (National ID, Passport Number, etc...)
+ (intext:"passport" OR intext:"passport no" OR intext:"passport number" OR intext:"national id" OR intext:"TC kimlik" OR intext:"dni" OR intext:"número de identidad" OR intext:"身份证")

### PII (Telephone number - all formats)
+ (intext:"phone" OR intext:"tel" OR intext:"mobile" OR intext:"cell" OR intext:"telefon" OR intext:"teléfono") (intext:"+" OR intext:"(")

### PII (Address, office, etc...)
+ (intext:"address" OR intext:"adres" OR intext:"direccion" OR intext:"adresse" OR intext:"şehir" OR intext:"city") (intext:"street" OR intext:"sokak" OR intext:"avenue" OR intext:"av." OR intext:"st.")

### PII (Financial Information, Bank Accounts, Credit Cards, etc...)
+ (intext:"bank" OR intext:"IBAN" OR intext:"account number" OR intext:"account no" OR intext:"credit card" OR intext:"kart numarası" OR intext:"creditcard") (intext:"statement" OR intext:"salary" OR intext:"payroll" OR intext:"compensation")


## Rogue Mobile App Finding Techniques
### Through Mobile App Name
+ ("Mobile AppName") site:apkpure.com OR site:apkpure.net OR site:apkmirror.com OR site:uptodown.com OR site:aptoide.com OR site:f-droid.org OR site:apkcombo.com OR site:apkmonk.com OR site:apkhere.com

### Through Company Name
+ ("Company Name") site:itch.io OR site:appbrain.com OR site:softonic.com OR site:global.app.mi.com OR site:soft112.com OR site:indusappstore.com OR site:chrome-stats.com OR site:appfill.com

## Rogue Website Domains
+ apkpure.com
+ apkpure.net
+ apkmirror.com
+ uptodown.com
+ aptoide.com
+ f-droid.org
+ apkcombo.com
+ apkmonk.com
+ apkhere.com
+ apk4fun.com
+ androidapksfree.com
+ apkfab.com
+ apkdone.com
+ apkfollow.com
+ apkgk.com
+ apkmody.io
+ happymod.com
+ moddroid.com
+ rexdl.com
+ appsapk.com
+ androidfilehost.com
+ github.com
+ dropbox.com
+ drive.google.com
+ galaxystore.samsung.com
+ slideme.org
+ steprimo.com
+ appadvice.com
+ humblebundle.com
+ tutuapp.com
+ apktime.com
+ app-sales.net
+ 9apps.onl
+ appvalley.signulous.com
+ itch.io
+ appbrain.com
+ softonic.com
+ global.app.mi.com
+ soft112.com
+ indusappstore.com
+ chrome-stats.com
+ appfill.com
