<details>
  <summary><b><u><font size="+2">Getting 404 trying to access some links/images</font></u></b></summary>

***

In order to handle paths and some attributes in the API with regards to extended ascii and internationalization efforts it is necessary to URL encode some strings and the web server will need to translate them for you.  Add the directive AllowEncodedSlashes On to your virtual host config like the following.

<img width="410" alt="Screenshot 2023-05-31 at 7 46 35 AM" src="https://github.com/opendcim/openDCIM/assets/1653882/4485161d-f95f-4e56-b7fb-3a077b8fa14a">

***
</details>