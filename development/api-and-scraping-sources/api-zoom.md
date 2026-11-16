# (API) - ZOOM

{% embed url="https://marketplace.zoom.us/user/build" %}

1. Click the plus icon for this version it is in the top left corner next to "Developer"
2. There are three kinds of app to make:

<figure><img src="../../.gitbook/assets/image (487).png" alt=""><figcaption></figcaption></figure>

3. For this one we will use Generalapp - (serverToServer is what i typically use)
4. For Dev purposes where it says "Select how the app is managed" since we are running the code locally and I am the only one using it&#x20;
   1. Select Admin-managed
5. Basic info is where your Credentials will be located nothing will be changed here
   1. Client ID
   2. Client Secret
6. On the left select Scopes&#x20;
   1. click add scope
   2. Search what you think you will need, we will be grabbing users phone so search for&#x20;

```
user:read:list_users:admin
```

```
user:read:user:admin
```

7. It should work after that, and you need to write the code for ti &#x20;
