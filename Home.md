Welcome to the Project1_Part3 wiki!
Lets discuss how to create an S3 bucket and deploy the static website on the S3 bucket

The following steps should be followed:

1. Start the AWS learner lab and login into it. Search S3 and click on "Create Bucket".Give a name for the bucket, here "project1part3aws", as shwon in Fig 1.1 .
![image](https://github.com/user-attachments/assets/e1ef9050-234b-4824-96bc-b15953ce59d0)
Fig 1.1


***

2. Now make the bucket ACL enabled as shown in Fig 1.2 .

![image](https://github.com/user-attachments/assets/9346edab-b687-464b-8f89-01f3ce2db178)
Fig 1.2


***

3. Now untick "Block all Public Access" as shown in Fig 1.3 .

![image](https://github.com/user-attachments/assets/9f1bdec5-e838-4f67-a0d4-ae1945e5db3b)
Fig 1.3


***

4. Now click on create bucket and bucket will be created with the name "project1part3aws", as shown in Fig 1.4 .

<img width="1470" alt="Screenshot 2024-10-06 at 10 20 10 PM" src="https://github.com/user-attachments/assets/fc99037d-7071-4c27-91e6-2e84fa71c891">
Fig 1.4


***

Now lets upload our project into the S3 bucket and host it.

Steps to upload and host a project is as follows:

1. Click on the bucket created, we need to upload our projects into this bucket. Click on upload and start uploading the project as shown in Fig 2.1 and once uploaded ,we can scroll bottom and click on upload button as shown in Fig 2.2 .

![image](https://github.com/user-attachments/assets/c6ae3e5c-042a-452d-9850-8bb7d952b387)

Fig 2.1

![image](https://github.com/user-attachments/assets/2a7e4346-eac5-46c6-b9b6-66223c3d8543)
Fig 2.2


***

2. Now we need to enable static website hosting which is present in properties,and also add index.html into the field as shown in Fig 2.3 .
![image](https://github.com/user-attachments/assets/37d30376-e78d-40f0-8d2b-97a3e9b8cd2c)
Fig 2.3


***

3.Save the changes and go back to objects. Click on all the objects. Now click on actions and make public using ACL as shown in Fig 2.4.

![image](https://github.com/user-attachments/assets/d7a39e6a-79bb-4618-a011-de60d393d883)

Fig 2.4

***
4. Now make it public as shown in Fig 2.5 and click on the public ip address of index.html to see the project hosted through AWS S3 as shown in Fig 2.6 .

![image](https://github.com/user-attachments/assets/cd2a4b5d-9d98-4fd4-a3f3-5c29d25908ae)

Fig 2.5 

![image](https://github.com/user-attachments/assets/6308bda0-ef82-4a23-886d-e71626ebadc4)
Fig 2.6


***

Now the website is hosted on AWS S3. Lets see the snapshots of the website hosted on S3:

1. Fig 3.1 is the index page of the project. We have addded Javascript functionality of back to top which is enabled as we scroll down the index page, shown in Fig 3.2 .

<img width="1470" alt="Screenshot 2024-10-06 at 10 17 52 PM" src="https://github.com/user-attachments/assets/1476c069-99d6-4574-99dc-7d0004c0aa2f">
Fig 3.1

<img width="1470" alt="Screenshot 2024-10-06 at 10 18 51 PM" src="https://github.com/user-attachments/assets/02c1d876-9518-4301-8ae6-7d531ab9f5a5">
Fig 3.2


***

2. Fig 3.3 shows about page of the project. We have added Javascript functionality onmouseover, which shows the role of the person when we move the mouse over their name.

<img width="1470" alt="Screenshot 2024-10-06 at 10 18 08 PM" src="https://github.com/user-attachments/assets/018a212f-c7a2-4704-b0b8-dc07d207b9cd">
Fig 3.3


***


3. Fig 3.4 shows contact page of the project. We have added two Javascript functionalities. One, form validation , which prevents from entering wrong input in the form field, as shown in Fig 3.5(No spaces are given in lastname, hence it shown "enter valid lastnamename"). Second, sending automated email from the admin mail id to the user mail id,using EmailJS, shown in Fig 3.6 and Fig 3.7 .

<img width="1470" alt="Screenshot 2024-10-06 at 10 18 15 PM" src="https://github.com/user-attachments/assets/455c7376-50f0-459c-8680-086d52366499">
Fig 3.4

<img width="1470" alt="Screenshot 2024-10-06 at 10 18 26 PM" src="https://github.com/user-attachments/assets/f5eee599-991d-4a77-a025-26e8abb4fd34">
Fig 3.5

<img width="1470" alt="Screenshot 2024-10-06 at 10 18 42 PM" src="https://github.com/user-attachments/assets/249578f8-dd77-4f91-aab5-11ae73b9d64d">
Fig 3.6


<img width="1470" alt="Screenshot 2024-10-07 at 3 46 39 PM" src="https://github.com/user-attachments/assets/9c735539-f395-42fc-a176-c056a1c5c5fd">
Fig 3.7

***


4. Fig 3.8 , Fig 3.9 and Fig 3.10 shows the mobile responsive functionality of the website using Bootstrap.

<img width="1470" alt="Screenshot 2024-10-06 at 10 19 02 PM" src="https://github.com/user-attachments/assets/205b27cd-c612-4902-a9f3-223a9fb143a5">
Fig 3.8

<img width="1470" alt="Screenshot 2024-10-06 at 10 19 31 PM" src="https://github.com/user-attachments/assets/35745849-954f-482e-be24-1f3d06f41faf">
Fig 3.9 

<img width="1470" alt="Screenshot 2024-10-06 at 10 19 22 PM" src="https://github.com/user-attachments/assets/1015b0c9-7114-4bab-b6f3-ac29d4647937">
Fig 3.10


***

Youtube link:
[Youtube Video for Project 1 Part3](https://youtu.be/2b5qqbUGr8Y)



