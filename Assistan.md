# Link Kayordomo with Google Assistant (or Alexa) #
If you want to tell your Assistant to search for some movie or tv show, you just:

## IFTTT ##
It is necessary to have a [IFTTT account](https://ifttt.com/). Then:

- Create a new Applet. For THIS, select **Google Assistant** and **Say a phrase with a text ingredient**
- In **What do you want to say** field, type the phrase you want to trigger this action and remember that the search terms for Alfa plugin will be the ingredient, and the ingredient must be declare as $. For example: **Kodi find $**
- For THAT, select **Web Hook**. Within **URL** field, type the public URL where Kayordomo is running and the port exposed (maybe you have to prepare your router a little bit for this). Then, you will have to put the action you want to trigger in Kayordomo and the parameters needed. For example **http://mypublicip:8083/alfaSearch?terms={{TextField}}**
- Wihtin **Method**, select GET.
- Within **Context/type** select text/plain


