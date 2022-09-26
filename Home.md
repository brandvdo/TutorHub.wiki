# **API Documentation**
<br/><br/>
 **POST**
 **/register**

ip/api/register

Body of post requires:
<ul>
         <li><p>String&nbsp; fullName</p></li>
         <li><p>String&nbsp; password</p></li>
         <li><p>String&nbsp; email</p></li>
         <li><p>int&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; profileType</p></li>
</ul>

<p>A successful post will reply with the user's ID, full name, and email address</p>
<br/><br/><br/><br/>

 **POST**
 **/login**

ip/api/login

Body of post requires:
<ul>
         <li><p>String&nbsp; email</p></li>
         <li><p>String&nbsp; password</p></li>
</ul>

<p>A successful post will reply with the a login token</p>