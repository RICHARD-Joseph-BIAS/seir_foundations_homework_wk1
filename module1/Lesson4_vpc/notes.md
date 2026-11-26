SEIR Foundations — Module 1, Lesson 4 Homework (Week 7): VPC, Draw the Map Before You Build the City.

This week we built a VPC network in one region "us-east-1a" that had the 1 main network, 3 Public subnet and two sets of private subnets. The below set of information is the what was used to create the"VPC network."

The network architecture is design to be in one region, such as "us-east-1a." 
The important aspect of the network is to be built in the "Public" Domain. 
This will is sure that the network can reach the world wide web = internet.

The main network used is as follows:
10.20.0.0/16

The purpose for subnetting is to provide different access point so that information will have continus connectivity.
There is a specific method to design the subnets that will make it easy to pin-point where infomation is access.
The design is having one public subnet with 3 ip address, and two private subnets with 3 ip addresses each.

The following subnets are how its designed:

Public n s h
A. 10.20.1.0/24
B. 10.20.2.0/24
C. 10.20.3.0/24

Private 1
A. 10.20.11.0/24
B. 10.20.12.0/24
C. 10.20.13.0/24

Private 2
A. 10.20.21.0/24
B. 10.20.22.0/24
C. 10.20.23.0/24