STEP-1:- We need to create or login into  an aws account because to access the aws resources

Step-2: After signing up we need to create an EC2 instances as below
![image](https://user-images.githubusercontent.com/98515769/156171370-85e2ab32-81f2-49ed-bfac-a335b94f901f.png)

Step-3: after following all steps we need to give access to Anywhere rather custom
![image](https://user-images.githubusercontent.com/98515769/156171600-d58707a8-5299-4bfc-ad9a-d17e170bebd7.png)

Step-4:after creating an instance it will ask to generate a key-pair value to access the perticular instance
Step-5: NO we need to load that key into puttygen tool because PuTTYgen is an key generator tool for creating SSH keys for PuTTY
![image](https://user-images.githubusercontent.com/98515769/156172032-6153ebec-7016-450c-b79c-7e50ea13af00.png)

Step-6: AFter loading that key we need to save as .ppk file which is a putty private key extension
Step-7: We need to connect the rails application to aws  by updating hostname in putty which was an public ip generated in Ec2 instance.
![image](https://user-images.githubusercontent.com/98515769/156172467-dbb1e1fe-7a12-48c3-b860-623361517dcb.png)

STep-8 we need to pull image from docker-hub into ec2 instance using command 
sudo docker run -it -p 3000:3000 gunayakkala/photosite:photositeapp
![image](https://user-images.githubusercontent.com/98515769/156172747-dfdbe0a2-f463-4ef1-87da-a80676d9a1a6.png)

Step-9 Navigate to 13.52.248.211:3000 to DISPLAY PAGE
![image](https://user-images.githubusercontent.com/98515769/156173045-9379f43e-dafa-4ac7-a430-e7271f67d446.png)

STEP-10: click on user to display each individual profile 
![image](https://user-images.githubusercontent.com/98515769/156173168-54641c90-c3b8-4040-a297-6efcdd9af3f7.png)

PROFILE-1
![image](https://user-images.githubusercontent.com/98515769/156173259-3ec7af28-23d0-46f9-87a6-8c20f89844e9.png)

PROFILE-2
![image](https://user-images.githubusercontent.com/98515769/156173317-ac7c1e0b-3ac7-4616-a95c-e525453d26d4.png)

Here we need to create a s3 BUCKET AND CODE TO IMPLEMENT IMAGES FROM BUCKET
![image](https://user-images.githubusercontent.com/98515769/156173531-168a2eba-cc29-4732-9d01-707bbd572928.png)



