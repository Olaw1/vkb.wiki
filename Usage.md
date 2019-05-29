### How to

Before you can use the library you have to include it in the webpage:
   
<script src="./VKB.js"><script>

Simplest example:
  
VKB.CreateKeyboard();
  
VKB.AutoBind();

CreateKeyboard function prepares the keyboard. AutoBind function finds every input of type text, email or password and adds event listener to them. Now if user selects one of the inputs in the page, the keyboard will appear beneath it, and user can type into it by clicking or touching the keys.