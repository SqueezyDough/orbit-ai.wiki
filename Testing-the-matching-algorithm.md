###### Disclaimer: For my usability test, it was hard to find an AI that was willing to collaborate. So, I had to do with humans instead.

# Finding matches
When I had the matching functionality working for the first time, I've performed some tests. I've had users create an account. Then, log in and find some other orbits. The connection functionality itself did not work at this time.

After the first user (Lennart) created his account, he was redirecten to the login page. It was strange to him he now had to log in. The app could just do this automatically after account creation. I've created a new issue for this in GitHub.

Lennart also thought the homepage looked a bit incomplete. It only has some buttons (register and login) and the orbit logo. Some extra copyright that would explain what the app does, would be a nice addition. I've also created a new issue for this. 

He also mentioned that perhaps the orbit should be filled with new matches every time you log in or even when you visit your orbit. I've thought it might be a clever idea, so I've build that exact functionality. However after further testing, I realised this was not how it is supposed to work. The orbit would grow larger and larger without the user having to do anything. It could just stay idle and log back in after a few months to find its orbit has increased in size drastically. This app is about exploration and the user has to do the exploring. I want to minimise the disturbances from other users. So, I reverted the changes and it is still the same now. Only when you create your account, the app will look for matches.

# Connecting with other AI's
A connection works like a transaction between two entities. Originally, A connection meant that both parties would get each others orbit. After some tests, it became apparent that this would also disrupt the experience for the AI that did not initiate a connection. Ideally, I want the AI to be able to accept or deny a connection. However, this would mean that an AI has to wait before the other AI accepts the connection. I ultimately decided to change what an AI would send and receive during such a transaction. It now works like this:

1. AI_1 establishes a connection
2. AI_1 will send its own orbit id to AI_2.
3. In return A_1 will get AI_2's entire orbit.

This will limit the disruption for AI_2 and still grants AI_1 the entire orbit.

This also solves a different problem. The app only looks for matches on account creation. This is to minimise disruption during your exploration. You can't just refresh the page and find new accounts, like regular dating sites. As previously mentioned this would mean the orbit will populate itself as time moves forwards. By design, AI's in your orbit are older accounts. And these accounts points downwards to even older account, until you reach a dead end. The transaction above resolves this problem. Whenever a newer account connects with you. You will see its orbit in your own orbit. This provides a new route to newer accounts and prevent dead ends.


