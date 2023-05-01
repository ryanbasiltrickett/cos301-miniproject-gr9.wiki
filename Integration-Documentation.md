# Integration Documentation


<html>
<body>
<h1>Authentication Documentation</h1>
<h3>REGISTER</h3>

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
<h3>LOGIN</h3>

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

<body>
<h1>EVENTS INTERFACE</h1>
<h3>EVENTS</h3>

Parameter | required/optional | description
-- | -- | --
Event title | required | The name of the event
Event Time | required | Time event is taking place
User | required | The username creator of the event
date | required | Date the event is taking pace

</div></b><!--EndFragment-->
</body>

<body>
<h3>EVENT STORE</h3>

Parameter | Required/Optional | Description
-- | -- | --
id | required | The unique id that is assigned to an event
type | required | The type of event organised
data | optional | The data provided regarding the event
timestamp | required | The time in which event was created

</div></b><!--EndFragment-->
</body>

<body>
<h1>NEWSFEED FEED INTERFACES</h1>
<h2>COMMENT</h3>

Parameter | Required / Optional | Description
-- | -- | --
Key | Required | The user’s API key .Unique key that authenticates that the correct user is making the request.
userID | Required | Unique Identifier that identifies each user
Username | Required | Username of the user commenting on Post
text | Required | The actual message comment

</div></b><!--EndFragment-->
</body>

<body>
<h3>POST</h3>

Parameter | Required / Optional | Description
-- | -- | --
Key | Required | The user’s API key .Unique key that authenticates that the correct user is making the request.
Description | optional | Small description underneath the post.
Time | Required | Timestamp of when the upload happened.
Location | Optional | Location where the post was shared.
AuthortId ? | required | Unique ID of the user
author | required | Name of the user
comments | optional | The remarks other users had on the post
hashtags | optional | The option to add certain tags to the post
mediaURL | optional | If the post references another it can have a URL
published | required | When the post was published
likes | required | Number of likes the post recieved

</div></b><!--EndFragment-->
</body>

<body>
<h3>RECENT POST</h3>

parameter | required/optional | description
-- | -- | --
postId | required | The unique identification of the post
post Description | optional | The description of the post
published | required | The time the post  was uploaded
image | optional | The image of the post
location | required | The location of the post

</div></b><!--EndFragment-->
</body>

<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-b5c4d55d-7fff-2f16-9b35-ba12771f6d1a"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">POSTS INTERFACES</span></p><br /><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Comment</span></p><br /><div dir="ltr" style="margin-left:0pt;" align="left">

parameter | required/optional | description
-- | -- | --
userID | required | The unique identification of the user
text | required | The text content of the comment
username | required | The name of the user commenting

</div></b><!--EndFragment-->
</body>

<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-7950e09e-7fff-929f-4e2e-c30aaab50184"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Delete Post&nbsp;</span></p><br /><div dir="ltr" style="margin-left:0pt;" align="left">

parameter | required/optional | description
-- | -- | --
postId | required | The postId needed to remove post

</div></b><!--EndFragment-->
</body>

<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-aca61afb-7fff-bfb8-b4ce-fb806ca829f2"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Likes</span></p><br /><div dir="ltr" style="margin-left:0pt;" align="left">

parameter | required/optional | description
-- | -- | --
postId | required | The postId needed to remove post
userID | required | The unique identification of the user
value | required | The number of like for the post

</div></b><!--EndFragment-->
</body>

<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-1d865c4b-7fff-171c-129e-4e760bbd15c2"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:13.999999999999998pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">PROFILE INTERFACES</span></p><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Account details</span></p><br /><div dir="ltr" style="margin-left:0pt;" align="left">

parameter | required/optional | description
-- | -- | --
username | optional | The name of the user commenting
bio | optional | The description of the user
name | optional | Name of the user
visibility | optional | If user wants to be seen by other users or not
timeLeft | required | The time that the user has left
email | required | The email user registered with
photoURL | optional | The photo the user has as a profile
password | required | The password user uses to login
status | required | state in which the user profile is in

</div></b><!--EndFragment-->
</body>

<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-334a458a-7fff-5d6b-b2d4-44b806322f24"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">ADDRESS DETAILS</span></p><br /><div dir="ltr" style="margin-left:0pt;" align="left">

parameter | required/optional | description
-- | -- | --
Residential Area | optional | Where the user resides
Work area | optional | Location of work
status | optional | Status of the profile

</div></b><!--EndFragment-->
</body>

<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-27fe8feb-7fff-a5a3-34c3-ef63d612e4de"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">CONTACT DETAILS</span></p><br /><br /><div dir="ltr" style="margin-left:0pt;" align="left">

parameter | required/optional | description
-- | -- | --
Cellphone | optional | The user’s cellphone number
status | optional | Status of profile

</div></b><!--EndFragment-->
</body>

<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-860db67a-7fff-dd80-7d0d-47798b45b4d1"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">OCCUPATION DETAILS</span></p><br /><br /><div dir="ltr" style="margin-left:0pt;" align="left">

parameter | required/optional | description
-- | -- | --
HouseHold Income | optional | The amount of combined salary a household has
occupation | optional | The position and profession user has
status | optional | Status of the profile

</div></b><!--EndFragment-->
</body>

<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-80376db2-7fff-1817-5284-5f43035b7773"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">PERSONAL DETAILS</span></p><br /><div dir="ltr" style="margin-left:0pt;" align="left">

parameter | required/optional | description
-- | -- | --
Age | optional | Age of the user
gender | optional | Gender of the user
ethinicity | optional | Ethnicity of the user
status | optional | Status of the profile

</div></b><!--EndFragment-->
</body>
</html>