# AD Users and computers add a email alias / proxy Email to a users account

I ran into a issue that a user needed a email from a deleted account. The account was not recoverable it was deleted to long ago

If you haven't turn on Advanced features

<figure><img src="../../../.gitbook/assets/image (489).png" alt=""><figcaption></figcaption></figure>

Find a user - (Manually, the find feature wont give you the editor) - click on attribute Editor&#x20;

<figure><img src="../../../.gitbook/assets/image (490).png" alt=""><figcaption></figcaption></figure>

In attribute editor find proxy address

* Add "smtp:j.doe@theitbros.com" or whatever the email address you want&#x20;
* The capital SMTP is the main email, when adding a second one keep smtp lower denoting t5he secondary address&#x20;

<figure><img src="../../../.gitbook/assets/image (491).png" alt=""><figcaption></figcaption></figure>

save and that user should get the emails from the secondary address in the main inbox&#x20;
