How I put each EC2 in a different public subnet.

When creating/launching the EC2, I had to go into the networking and change the VPC to the one I created. 
Since I was in a new VPC, I had to create a new security group. In the security gruop I added inbound rules to allow port 80 and port 22 so it would allow traffic in. I did not touch the outbound rules.
I should have created the security group before starting to launch the EC2 as I had to press the refresh icon to make sure it showed up in the list.
And then in the advanced area in networking I make sure it was going into the correct zone I wanted it in based off of the subnetting plan I wrote up.
Added the user data and then launched. Waited a min and then went to the public site and it came up. Took a screenshot and did the same for the others. 
Made sure I had everyting needed for the evidence tables and such and then terminated the instances. And then I had to remove the VPC, followed the prompts for that and for the NAT gatweay and then delted the VPC.
Refreshed everything and made sure it was gone as AWS will charge you for having a VPC, even if not actively being used.
I had the class video playing in the background and made sure I followed it step by step. 
