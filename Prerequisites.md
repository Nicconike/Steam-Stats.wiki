Wiki Page for the explanation of [Prerequisites](https://github.com/Nicconike/Steam-Stats/blob/master/README.md#prerequisites) in a detailed manner

***
## Steam Web API Key
* Open [this](https://steamcommunity.com/dev) link in a new browser tab.
* You will see a webpage like below. Now click on the highlighted text as shown in the screenshot below. You can click on any one of the 3 highlighted ways to continue
![Steam Web API Key](https://github.com/Nicconike/Steam-Stats/assets/38905025/2b76aec8-9699-4167-9839-2b4b318df16f)
* By clicking on it you will be prompted to login to your steam account first. After logging in you see below page:
![Register Key](https://github.com/Nicconike/Steam-Stats/assets/38905025/a2f7381b-95be-4a51-baea-c7fbebcf624b)
* Write any text in domain name. For example, Steam Stats or Github Profile, etc
* Agree to the [Steam Web API Terms of Use](https://steamcommunity.com/dev/apiterms) and click on register.
* If you have enabled Steam Guard Mobile Authenticator(which you should enable) then you will get a confirmation request for approval like below:
![Steam Guard](https://github.com/Nicconike/Steam-Stats/assets/38905025/6525e40d-efe4-4e38-924d-4f8de02c7a67)
![Confirm API Creation](https://github.com/Nicconike/Steam-Stats/assets/38905025/6f075073-9368-4e05-b5c0-f57ea9b3b13f)
* Copy the generated API key and save it in the GitHub Repo Secrets
![Repo Secrets](https://github.com/Nicconike/Steam-Stats/assets/38905025/6d1a2f57-5c53-4f32-b16d-8e0ed85c3ed9)
***
## GitHub API Token
* Please refer [this](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens#creating-a-personal-access-token-classic) GitHub doc on how to create and manage personal access tokens(classic)
* Generate new classic PAT by **_only selecting repo and workflow_** access scopes
* After token creation add it to your repo secrets just like the API key

**Note:** By default GitHub Actions provides a token as GITHUB_TOKEN as well
***
## Markdown Comments
* **Steam User Stats** - Add below comments in your readme file to get Steam Account Stats & Recently Played Games where you want the steam stats to be generated and embedded on
  ```md
  <!-- Steam-Stats start -->
  <!-- Steam-Stats end -->
  ```
* **Steam Workshop Stats** - Add below comments in your readme file to get Steam Workshop Stats from your Steam Account
  ```md
  <!-- Steam-Workshop start -->
  <!-- Steam-Workshop end -->
  ```
* **Note:** Steam Workshop Stats is a optional feature and you can ignore it if there is no content uploaded in your Steam Workshop
***
## Steam ID
Well, there are multiple ways to get your steam ID and below is one from the many:
* Go to your profile in the steam desktop client, you will be able to see the profile link and from this url you can take the steam id. But if you have set a custom ID then the URL would have been replaced by the custom name
* If the above step didn't help you in getting the steam id, then follow this:
* Go to your profile on top right and click on Account details

  ![Steam Profile](https://github.com/Nicconike/Steam-Stats/assets/38905025/55fa19b8-e4df-4b76-8d5b-7aa8b18c457f)
* Now copy your Steam ID from the webpage as shown below

  ![Steam ID](https://github.com/Nicconike/Steam-Stats/assets/38905025/5ee3e063-fecc-45af-976c-b681f21ff43c)
* Save it in your repo as Repository Variables

  ![Repo Variables](https://github.com/Nicconike/Steam-Stats/assets/38905025/422728b5-70fb-41dd-bc57-9bb49c206115)
***
## Steam Custom ID
* If you have already set your custom ID or URL previously then you can get it directly from your steam profile URL
* If not set yet, then go to your profile settings - General tab
* Add a custom name as shown below in the screenshot. And this will be your Steam Custom ID as well
  ![Custom URL](https://github.com/Nicconike/Steam-Stats/assets/38905025/86eb4ec0-3be7-4d11-ada3-3e5c1e587b50)

***

Atmost it will take 5 mins to setup all the Prerequisites. Thank you for your patience!