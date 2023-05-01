# Integration Documentation


<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-4868535a-7fff-12d1-ba7b-d9f268024e1f"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">REGISTER</span></p><br /><div dir="ltr" style="margin-left:0pt;" align="left">

Parameter | Required / Optional | Description
-- | -- | --
Key | Required | The user’s API key .Unique key that authenticates that the correct user is making the request.
Username | Required | The user’s name. Associated with the user’s newly created profile
Email | Required | The user’s email. To authenticate a user’s identity
Password | Required | The user’s password. To give the user access to their account
photoURL | optional |  

</div><br /></b><!--EndFragment-->
</body>
</html>

</div><br /></b><!--EndFragment-->
</body>

<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-e456639f-7fff-285a-644d-ae9d6018f708"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">LOGIN</span></p><div dir="ltr" style="margin-left:0pt;" align="left">

Parameter | Required / Optional | Description
-- | -- | --
Key | Required | The user’s API key .Unique key that authenticates that the correct user is making the request.
Username | Required | The user’s name.To give them access to their account.
Password | Required | The user’s password. To give the user access to their account

</div><br /></b><!--EndFragment-->
</body>

<body>
<h1> BROWSE INTERFACES</h1>
<h3> GET POST </h3>

Parameter | Required/optional | Description
-- | -- | --
author | required | The author who owns the post
description | required | The description of the post
location | required | Location where post was made
published | required | The time the post was published
time | required | Time remaining
photo | required | Photo of the post

</div></b><!--EndFragment-->
</body>

<body>
<h3>GET USER</h3>
Parameter | required/optional | description
-- | -- | --
id | required | The id of a user in DB

</div></b><!--EndFragment-->
</body>
</html>