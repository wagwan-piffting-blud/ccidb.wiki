# Windows Installation
---
We will start by visiting [Bitnami's WAPP installer page](https://bitnami.com/stack/wapp/installer). Once there, click on the orange download link, then click "No thanks, just take me to the download". The installer will then download.

![Screenshot_23](https://user-images.githubusercontent.com/68403205/194708248-38257399-0cb4-4c9b-a2ec-dfb9f6e873d8.png)
![Screenshot_24](https://user-images.githubusercontent.com/68403205/194708247-aad454a8-7a96-4108-8b07-4c5ddec08c8e.png)
![Screenshot_25](https://user-images.githubusercontent.com/68403205/194708246-f827fe89-ee4b-45b3-88a0-480ec2a1c871.png)

Once downloaded, run it and click "Next". Make sure to uncheck ALL the options on the "Select Components" screen, as these are not needed and simply clutter your hard drive. Choose a location to install to (in this case I used `C:\Users\username\Documents\wapp`), then choose a PostgreSQL root password. **MAKE SURE TO WRITE THIS PASSWORD DOWN, YOU WILL NEED IT LATER!** Next, uncheck "Launch wappstack in the cloud with Bitnami", and click next once more. The installation will take between 5-10 minutes depending on your machine's hardware. You may see a window asking you to allow Apache HTTP server through the Windows Firewall, please allow it. Once installation is complete, UNCHECK "Launch WAPP packaged by Bitnami", and close the installer by clicking "Finish".

![Bitnami WAPP Installer](https://user-images.githubusercontent.com/68403205/194708062-b19c154e-b664-4211-a095-27060b285bfe.png)
![Bitnami WAPP Installer](https://user-images.githubusercontent.com/68403205/194708061-1926f243-4f53-4ffc-ae3c-083e99d6a3a5.png)
![Bitnami WAPP Installer](https://user-images.githubusercontent.com/68403205/194708060-e43afa82-af87-4828-83b2-74de3b53a56b.png)
![Bitnami WAPP Installer](https://user-images.githubusercontent.com/68403205/194708059-210e60e4-08dd-4694-a8b9-8837d41702fd.png)
![Bitnami WAPP Installer](https://user-images.githubusercontent.com/68403205/194708058-6d94304a-3a58-42c3-90e3-de047a2550e3.png)
![Bitnami WAPP Installer](https://user-images.githubusercontent.com/68403205/194708057-31184d1c-f65b-4621-9e0d-ef0bfdd0bb92.png)
![Bitnami WAPP Installer](https://user-images.githubusercontent.com/68403205/194708056-86fb869f-b7b6-46cb-9e27-953954337113.png)
![Bitnami WAPP Installer](https://user-images.githubusercontent.com/68403205/194708055-c0b51881-0aef-4a2d-8f69-a0ac04d823a7.png)
![Bitnami WAPP Installer](https://user-images.githubusercontent.com/68403205/194708053-3e83035e-88fa-4b80-8bd6-6275b5e7aa48.png)

Now, we need to make some changes to our `PHP.ini` and `httpd.conf` files to allow CCIDB to work at maximum efficiency.

Navigate to the WAPP directory (for example, `C:\Users\username\Documents\wapp`), then the `apache2` folder, then the `conf` folder. Open the file named `httpd.conf` with a text editor and add the following line to the very end of it:

`LoadModule speling_module modules/mod_speling.so`

Next, navigate back to the main WAPP directory, then the `php` folder. Open php.ini with a text editor and add the following lines to the end of the file:

```
extension=fileinfo
post_max_size = 100M
memory_limit = 1G
```

Now it is time to add the CCIDB source to the `htdocs` directory. 

You can download the source a number of ways, but the easiest is by downloading it as a ZIP from GitHub directly. See image below.

![Download ZIP button](https://user-images.githubusercontent.com/68403205/194708028-e4509db3-b5d6-4a45-9f2d-45e19d1bb99e.png)

Next, navigate to the main WAPP directory, then apache2, then htdocs. Delete EVERYTHING that is in there (there are some default files that are generated on install, you do not need these) and replace it with the source code of CCIDB you just downloaded. Before we can launch the server, we need to change out the credentials we will use for accessing the databases for the first time and subsequent times. Open the folder `requires` in `htdocs`, then open the `database.php` file with a text editor. Change the top 2 lines to be what you want, and the 3rd line to be what you specified as the root password earlier in the WAPP installer (you wrote it down, right?).

```
$_SESSION['postgres_username'] = 	  'YOUR_USERNAME_HERE'; //This should be a username you will ONLY use in case of database emergencies.
$_SESSION['postgres_password'] = 	  'YOUR_PASSWORD_HERE'; //This should be a password you will ONLY use in case of database emergencies.
$_SESSION['pgsql_start_password'] =       'YOUR_PGSQL_PASS_HERE'; //This is the "root" password you wrote down earlier.
```

For example, if I want "wagwan" to be my username, and "piffting" to be my password, and I entered "R00tPswD!" in the WAPP installer, those lines would look like this:

```
$_SESSION['postgres_username'] = 	  'wagwan';
$_SESSION['postgres_password'] = 	  'piffting';
$_SESSION['pgsql_start_password'] =       'R00tPswD!';
```

Make sure you save your changes! Now, we are ready to finally run CCIDB for the first time.

Launch the file `manager-windows.exe` in the main WAPP directory as an admin, click the "Manage Servers" tab, then "Restart All" at the bottom. Wait for them to say "Running", then click back to the "Welcome" screen, and finally click "Go to Application".

![Bitnami WAPP Manager](https://user-images.githubusercontent.com/68403205/194708177-f99d156e-a2df-4f12-b7de-06f274c98658.png)
![Bitnami WAPP Manager](https://user-images.githubusercontent.com/68403205/194708176-db53c84a-e0ba-47c2-bbc5-6c91ea952391.png)

If you see the following screen, you should be good to go!

![Initializer Screen](https://user-images.githubusercontent.com/68403205/194707991-70394222-0dd5-4604-b58b-80e95466a409.png)

If for whatever reason you do NOT see the above screen, make an issue on the repo and I will look into it. Otherwise, click the word "initializer", fill out the details, and click "Proceed". If all goes well, you will be able to log in and use CCIDB right away.