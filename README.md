<p align="center">
<img src="https://i.imgur.com/Clzj7Xs.png" alt="osTicket logo"/>
</p>

<h1>osTicket - Ticket Lifecycle Examples</h1>
This walkthrough involves creating tickets as end users. We will then observe all the ticket properties and respond to them as help desk professionals. This builds upon the previous project: osTicket: Post-Installation Configuration.<br />


<h2>Environments Used</h2>

- Microsoft Azure
- macOS (Host Machine)
- Windows 10
- Windows App (Remote Desktop)

<h2>Technology/Applications/Services </h2>

- osTicket
- Azure Virtual Machines




<h2>Walkthrough</h2>

</br>
<h3 align="center">
  Let’s create our first ticket as an end user
</h3>
</br>

As an end user named Karen, we create a ticket</br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;- Issue: Banking System Down

  
<img width="1170" height="1382" alt="image" src="https://github.com/user-attachments/assets/a1b8c346-576b-4cee-8f5f-b08b8ff5514c" />
</p>
<br />
<p>
As a Help Desk Agent (John), observe the ticket’s properties(ex. Priority, Department, SLA, Assigned To)
  

<img width="554" height="470" alt="image" src="https://github.com/user-attachments/assets/a4de5ce2-cac4-4512-909a-c8e83969cbd7" />
</p>
<br />




<img width="1318" height="1306" alt="image" src="https://github.com/user-attachments/assets/a9108fd9-f9a7-43ff-bf71-efdd096bd114" />

<br />

<p>
Set Properties to the ticket<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;- SLA Plan: Sev-A (1 hour, 24/7)<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;- Help topic: Business Critical Outage<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;- Assign to: Online Banking <br />
*Each of these updates show up in the tickets thread for the agents to see(not the end-user) 


<img width="628" height="370" alt="image" src="https://github.com/user-attachments/assets/50c18a2c-07a4-4870-858b-7bee93b25eab" />
</p>
<br />




<img width="624" height="360" alt="image" src="https://github.com/user-attachments/assets/0eac9f0f-5e32-45a3-9296-1f4a753f469e" />

<br />




<img width="1306" height="464" alt="image" src="https://github.com/user-attachments/assets/646b59f6-bf44-4eaa-8806-09fde133eefc" />
</p>
<br />
<p>
We can even log in as Help Desk Agent Jane and work the ticket to completion.
</p>



<img width="262" height="228" alt="image" src="https://github.com/user-attachments/assets/c26ff763-ad15-408c-ab32-8157cecfeafa" />

<br />

<p>
As Jane we can assign the ticket to ourselves. This can be good practice as it lets John and other agents know that they can focus on another ticket.
</p>


<img width="420" height="188" alt="image" src="https://github.com/user-attachments/assets/38f8c0a7-ad04-4c4d-85d5-4fa1d667ca7a" />
</p>
<br />
<p>
Even if the complete solution isn’t found, it is good, maybe even a requirement in some companies to provide the end user with updates like the following.(In most ticketing systems, users receive an email when there’s an update.)
</p>



<img width="610" height="284" alt="image" src="https://github.com/user-attachments/assets/7420cd16-d91d-4356-9477-cd95d24d0dfe" />
</p>
<br />
<p>
We found the solution.

  
</p>



<img width="602" height="260" alt="image" src="https://github.com/user-attachments/assets/e7fa6ec8-0da9-4eb5-8ae8-de3e50bdbb30" />
</p>
<br />
<p>
Since the problem is solved, by clicking the ticket’s “Status:”, we can change the status to Resolved instead of Open.
</p>

<img width="536" height="150" alt="image" src="https://github.com/user-attachments/assets/5b6ce9d3-1903-4815-bfe9-f836929f227d" />
</p>
<br />
<p>
And with the previous step, the ticket is removed from the list of tickets. So agents can focus on other ongoing tickets or if empty, they can be ready for future tickets.
</p>



<img width="632" height="122" alt="image" src="https://github.com/user-attachments/assets/365f7815-5001-4f05-a1ce-59dcc9a181cc" />
</p>
<br />
<p>
As an admin or an agent with a lot of permissions, you can still view tickets that have been closed.
Admin/Agent Panel -> Tickets -> Closed


</p>



<img width="464" height="176" alt="image" src="https://github.com/user-attachments/assets/6937b244-00e2-4585-9828-19424ac165b6" />

<br />

<p>
  <h3 align="center">
Now let’s solve another ticket.<br />
  </h3>
As an end user named Ken, we create a ticket.<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;- Issue: Use of Adobe Software 
</p>


<img width="542" height="514" alt="image" src="https://github.com/user-attachments/assets/65c7bf13-85e6-4467-8e37-b60135c09952" />
</p>
<br />

<p>
*Let's say we had a phone call with Ken. He says only 2 people in the accounting department are having difficulty with using the software. This is key information in determining the SLA Plan for the ticket. We pick plan C instead of A or B.
</p>

<br />

<p>
As a Help Desk Agent (John), we will resolve the ticket.<br />
Set Properties to the ticket<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;- SLA Plan: Sev-C (8 hours, 24/5)<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;- Help topic: General Inquiry/Other<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;- Assign to: Support/John Doe(myself) 
 </p>


<img width="628" height="386" alt="image" src="https://github.com/user-attachments/assets/dcce05ea-7c13-4cb9-bf16-93fc61975d08" />
</p>
<br />

<p>
In a phone call, we tell Ken that the 2 people in the accounting department should restart their computer to solve the issue, since there were a lot of updates yesterday. Ken will call us back after lunch to let us know if it worked. We should make an update of this on osTicket like the following. 
</p>


<img width="606" height="354" alt="image" src="https://github.com/user-attachments/assets/4b54927e-c5d1-47d2-8c01-dc9ae334a02f" />
</p>
<br />
<p>
On a phone call after lunch, Ken tells us restarting made it work. We update once again and close the ticket like we’ve done before.
</p>



<img width="612" height="352" alt="image" src="https://github.com/user-attachments/assets/2696c9ae-cd85-444c-b43c-d1ada95ebc10" />
</p>
<br />

<h3 align="center">
  *TIPS
</h3>

<br />

<p>
In the previous ticket a lot of communication happened via phone call. In some cases, the issue from the start may be introduced through phone, chat app, email, web form, or maybe even you run into someone in your hall or they come to your desk.
</p>
<br />
<p>
It is good practice to still create a ticket for this, even if you can solve the issue on the spot.
Agent Panel -> Tickets -> New Ticket
</p>


<img width="632" height="556" alt="image" src="https://github.com/user-attachments/assets/3bb32be0-0675-4f9b-8d73-51f5d9125fe0" />
