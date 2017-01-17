## Translation Overview
You can translate everything into as many languages as you wish. Here's the rundown:

1. Label translation (labels etc.) are handled in the App Resources
2. Messages (like recaptcha invalid) are also in the App Resources

## Adding Another Language
Pre-Requisites (standard for DNN/2sxc):

1. Ensure DNN has the language activated
2. Ensure 2sxc has the language activated

Steps to translate

1. Go to App Resources, switch to the language tab, and translate

## Adding More Resource-Fields
1. Go to App Configuration
2. Go to the App-tab
3. Go to the Configure Resources
4. Add fields as you need them
5. In the template, use `@App.Resources.YourNameHere` etc.