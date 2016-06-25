Welcome to the google-live-chatroom wiki!

**App URL**

http://iems5718a.appspot.com/

Test account: livechatroomtest Password: livechatroom

**System Design**

This project developed an innovative chatroom system which facilitate
the interaction between chatroom and online video.

View chatrooms: Visitors should firstly sign in to experience our
functions. In the homepage, visitors could see the chatrooms created by
other visitors, choose a chatroom he or she is interested in, and then he or
she would enter a page to watch online video and chat with other visitors
at the same time. In the chatroom, visitors could have real-time chatting
with other visitors and use the recommendation function to mark some
interesting moments of the video and share with other visitors.

Create new chatrooms: Despite of viewing chatroom, visitors could also
create chatrooms. In the homepage, visitors could enter the personal
center, some basic personal information will be shown in this page. And
then visitors could fill in a form to create the new chatroom. After
creating new chatroom, the chatroom will be added in the chatroom list,
and visitors can easily manage their chatroom, such as adding or close
(delete) the chatrooms.

**Third Party Libraries**

As for server side, no third party libraries were exploited in this project.
We designed our application with GAE web framework in Python
(webapp2) and used GAE Authentication Service for login/logout,
template engine (Jinja2) to render HTML and the datastore to store data.
Some example codes on GitHub about Channel Python API were
modified and reused in our Python program.
And regarding front-end framework, we borrowed some layouts, designs
and images from Bootstrap. jQuery JavaScript Library was also used to
deal with JS events.