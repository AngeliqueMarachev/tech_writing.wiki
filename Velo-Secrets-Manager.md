# Velo: About the Secrets Manager

> Visit the [Velo by Wix website](https://www.wix.com/velo) to onboard and continue learning.

Velo's Secrets Manager lets you securely store secrets such as API keys. The value of each secret is safely stored and encrypted in the Secrets Manager in your site's dashboard so that only you can access it. You choose a name for each secret, which is used in your site's code.

![Secrets Manager](https://github.com/AngeliqueMarachev/jpdocu/blob/main/Screenshot%202024-03-29%20at%2014.27.08.png)


To use the Secrets Manager:

* Wix Studio: If necessary, click  and then **Start Coding**.
* Wix Editor: [Enable Velo Dev Mode](https://dev.wix.com/docs/develop-websites/articles/code-tutorials/wix-members/enabling-custom-site-registration) for your site.

To access the Secrets Manager:

Select **Developer Tools** from the Code sidebar (Wix studio), or the Velo Sidebar (Wix Editor). Under the Security section, select **Secrets Manager**. Alternatively, you can select **Developer Tools** in your site's [dashboard](https://support.wix.com/en/article/accessing-your-sites-dashboard). Then select **Secrets Manager**.

### Protect Your Secrets
Sometimes you may need to add private information such as an API key to your site's code. For example, Velo allows you to integrate 3rd-party services with your site, such as Stripe and SendGrid. Some 3rd-party services require an API key for authentication. The service provides you with the key, which you add to the code that calls their service.

API keys and other Secrets are a sensitive resource, since they usually allow you to perform restricted operations. Never add secrets to your page, site, and public code, since anyone can access them. Backend code is secured, but you should follow security best practices and store your secrets separately from the code. Here's why:

**Code Sharing:** You may want to collaborate and share your code with others or manage it in a public repository, increasing the potential for accidental leakage of secrets.

**Code Reuse**: Since code is often reused, your hardcoded secrets may be copied, increasing risk of exposure.

**Public Exposure**: Hardcoded secrets are visible on your screen, exposing them to potential passerby.

Instead of hardcoding your secrets, you can use the Secrets Manager and the Velo [Secrets API](https://www.wix.com/corvid/reference/wix-secrets-backend.html) to safely work with secrets in your code.

### How It Works
Follow this general procedure for working with API keys or other secrets using the Secrets Manager:

Get private information such as an API key from a 3rd-party service.
Store the private information as a new secret in the Secrets Manager. Assign a name to the secret.
In your backend code, instead of hardcoding the API key, use the getSecret() function with the secret name assigned in the Secrets Manager. When the code runs, the value of the secret is extracted from the Secrets Manager.

```
import {`getSecret`} from `'wix-secrets-backend'`;

//...
const mySecret = await getSecret("myApiKeyName");
```

# Velo: Working with the Secrets Manager
> Visit the [Velo by Wix website](https://www.wix.com/velo) to onboard and continue learning.

Velo's [Secrets Manager](https://support.wix.com/en/article/corvid-about-the-secrets-manager) lets you securely store secrets such as API keys in your site's dashboard.  The value of each secret is safely stored and encrypted in the Secrets Manager so that only you can access it. You choose a name for each secret, which is used in your site's code.

To use the Secrets Manager, click  and then **Start Coding** (Wix Studio), or enable [Velo Dev Mode](https://support.wix.com/en/article/enabling-corvid) for your site (Wix Editor).

> **Notes:**
> If you duplicate your site, secrets stored in the Secrets Manager are not transferred to the duplicated site.
> If you transfer your site, only the new site owner will have access to secrets stored in the Secrets Manager.

## Access the Secrets Manager
To access the Secrets Manager, do the following:

1. Select **Developer Tools** from the Code sidebar (Wix studio), or the Velo Sidebar (Wix Editor). Under the **Security** section, select **Secrets Manager**. Alternatively, you can select **Developer Tools** in your site's [dashboard](https://support.wix.com/en/article/accessing-your-sites-dashboard). Then select **Secrets Manager**.

2. Select **Secrets Manager**.
![Sectrets Manager empty state](https://github.com/AngeliqueMarachev/jpdocu/blob/main/Screenshot%202024-03-29%20at%2015.45.47.png)

## Manage Your Secrets
You can store, view, edit, and delete secrets in the **Secrets Manager**.

<details>
<summary>Add a Secret</summary>
<br>
At the top right of the Secrets Manager, click Add Secret.
In the Add Secret panel, fill in the following:

* **Name**: Give your secret a meaningful name that's easy to identify. The Secrets Manager can hold up to 64 unique secrets consisting of alphanumeric characters, numbers, and the following special characters: underscore (_), and dash (-). Spaces and other symbols are not supported.

* **Value**: Enter the actual value of the secret, such as an API key.

* **Description**: Optionally enter a description of your secret.
![Add Secret](https://github.com/AngeliqueMarachev/jpdocu/blob/main/Screenshot%202024-03-29%20at%2015.53.18.png)

3. Click Add Secret.
The secret is added and stored in the Secrets Manager. The name and description are displayed, and the secret is hidden.
![Stored Secrets](https://github.com/AngeliqueMarachev/jpdocu/blob/main/Screenshot%202024-03-29%20at%2015.55.25.png)
</details>

<details>
<summary>Edit a Secret</summary>
<br>
> Warning: Changing a secret's name or value will break all code that implements the secret.

1. For the secret you want to edit, hover over it and and select Edit.

2. To change the secret's name or description, click the field and edit the text.
![](https://github.com/AngeliqueMarachev/jpdocu/blob/main/Screenshot%202024-03-29%20at%2015.57.22.png)

3. To change the secret's value:
* Click Retrieve Value. The value of the secret appears as a series of dots.
![Retrieve Value](https://github.com/AngeliqueMarachev/jpdocu/blob/main/Screenshot%202024-03-29%20at%2015.59.11.png)

* Optionally click the View icon to view the value.
![View Value](https://github.com/AngeliqueMarachev/jpdocu/blob/main/Screenshot%202024-03-29%20at%2016.01.04.png)
* Click the field and edit the text.

4. Click Change Secret.
</details>

<details>
<summary>Delete a Secret</summary>
<br>
> Warning: Deleting a secret will break all code that implements the secret.
You cannot restore a deleted secret.

1. For the secret you want to delete, click the Trash Bin icon.
2. Click Delete Secret to confirm.
The secret is removed from the Secrets Manager.
</details>