

| Instance | Date (local) | Time zone        | AZ         | Public subnet (from my design) | Private IPv4 | VPC ID                | Instance ID         | Public IPv4 DNS                            | Screenshot                        | Terminated? |
| -------- | ------------ | ---------------- | ---------- | ------------------------------ | ------------ | --------------------- | ------------------- | ------------------------------------------ | --------------------------------- | ----------- |
| A        | 2026-11-29   | America/New York | us-east-1a | 10.178.1.0/24                  | 10.178.1.249 | vpc-080a8ef0719dadae8 | i-0a2701634ff42f9f9 | ec2-34-200-219-44.compute-a.amazonaws.com  | [screenshots/public_subnet_a.jpg](https://github.com/jwalker54-tech/seir-foundations-homework-/blob/main/module1/lesson4_vpc/screenshots/public_subnet_a.jpg) | Yes         |
| B        | 2026-11-29   | America/New York | us-east-1b | 10.178.2.0/24                  | 10.178.2.219 | vpc-080a8ef0719dadae8 | i-04764b44f247a7354 | ec2-13-220-197-144.compute-1.amazonaws.com | [screenshots/public_subnet_b.jpg](https://github.com/jwalker54-tech/seir-foundations-homework-/blob/main/module1/lesson4_vpc/screenshots/public_subnet_b.jpg) | Yes         |
| C        | 2026-11-29   | America/New York | us-east-1c | 10.178.2.0/24                  | 10.178.3.43  | vpc-080a8ef0719dadae8 | i-060bfd7fb3e56a1a0 | ec2-52-73-65-124.compute-a.amazonaws.com   | [screenshots/public_subnet_c.jpg](https://github.com/jwalker54-tech/seir-foundations-homework-/blob/main/module1/lesson4_vpc/screenshots/public_subnet_c.jpg) | Yes         |

 
 
 
| Item                                                    | File                                                                            | Done? |
| ------------------------------------------------------- | ------------------------------------------------------------------------------- | ----- |
| Bahga section 2.6                                       | —                                                                               | Yes   |
| `RFC_1918_Explanation.md`                               | —                                                                               | Yes   |
| Maarek SAA Section 27                                   | [screenshots/Maarek_Section27_quiz.jpg](https://github.com/jwalker54-tech/seir-foundations-homework-/blob/main/module1/lesson4_vpc/screenshots/Maarek_Section27_quiz.jpg)                                         | Yes   |
| Subnet Mask - Explained video                           | —                                                                               | Yes   |
| Professor Messer Network+ 1.6 and 1.7                   | —                                                                               | Yes   |
| Network architecture                                    | [network_architecture_JohnWalker.txt](https://github.com/jwalker54-tech/seir-foundations-homework-/blob/main/module1/lesson4_vpc/network_architecture_JohnWalker.txt)                                           | Yes   |
| Class EC2 lab in my VPC: port 80, one per public subnet | [screenshots/public_subnet_a.jpg](https://github.com/jwalker54-tech/seir-foundations-homework-/blob/main/module1/lesson4_vpc/screenshots/public_subnet_a.jpg)`, [screenshots/public_subnet_b.jpg](https://github.com/jwalker54-tech/seir-foundations-homework-/blob/main/module1/lesson4_vpc/screenshots/public_subnet_b.jpg) , [screenshots/public_subnet_c.jpg](https://github.com/jwalker54-tech/seir-foundations-homework-/blob/main/module1/lesson4_vpc/screenshots/public_subnet_c.jpg)  | Yes   |
| EC2 instance table (Section 5.4)                        | in this README                                                                  | Yes   |
| Notes: how I put each EC2 in a different subnet         | [lesson4_notes.md](https://github.com/jwalker54-tech/seir-foundations-homework-/blob/main/module1/lesson4_vpc/lesson4_notes.md)                                                              | Yes   |
| Cisco Binary Game                                       | [screenshots/binary_game_high_score.jpg](https://github.com/jwalker54-tech/seir-foundations-homework-/blob/main/module1/lesson4_vpc/screenshots/binary_game_high_score.jpg)                                        | Yes   |
| Subnetting practice (20 questions)                      | [subnetting_practice_JohnWalker.txt](https://github.com/jwalker54-tech/seir-foundations-homework-/blob/main/module1/lesson4_vpc/subnetting_practice_JohnWalker.txt)                                            | Yes   |

- **My binary game high score:** 11800
- **Subnetting practice: how many I got right on the first try (out of 20), and the one that took me longest:** questions 18-20 were involved, didnt get through them.
- **My VPC CIDR and region:** (for example `10.184.0.0/16` in `us-east-1`) : CIDR: 10.178.0.0/16 in us-east-1
- **The hardest part of the design, in 2–3 sentences:** making sure I did the IPs correct in the plan and that I followed it in the implementation and within the EC2 launching. Those numbers can be hard to see, I think I need new glasses. 
