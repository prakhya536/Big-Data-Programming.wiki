Task 1 : To find the frequency of words

Task 2 : Filter only the words that start with A

Task 3 : Identifying the prime number using map reduce

Implementation : 

Create a project named WordCount and import the required external jar files

![image](https://user-images.githubusercontent.com/78002737/106801419-5a51cc80-6627-11eb-95cd-b05ea90454f3.png)

create the necessary class files and export the project as jar files

![image](https://user-images.githubusercontent.com/78002737/106802711-f0d2bd80-6628-11eb-8cda-e7a6776bafe2.png)

![image](https://user-images.githubusercontent.com/78002737/106801976-f976c400-6627-11eb-8308-70a7eef7af3c.png)

![image](https://user-images.githubusercontent.com/78002737/106802369-7f930a80-6628-11eb-9162-31f3b8e7a500.png)

Moving WordCount file to Hadoop 

![image](https://user-images.githubusercontent.com/78002737/106803254-9f76fe00-6629-11eb-99b8-59f2c4a73a8a.png)

Executing Jar file using the following command: 

![image](https://user-images.githubusercontent.com/78002737/106803403-ccc3ac00-6629-11eb-8331-f3f744803cbf.png)

![image](https://user-images.githubusercontent.com/78002737/106803623-02689500-662a-11eb-8461-052224254b5a.png)

After excuting Jar file the output of Wordcount is 

![image](https://user-images.githubusercontent.com/78002737/106810439-8d4d8d80-6632-11eb-9ed6-bd9ac708b90a.png)

After execution of jar file check the output in HUE 

![image](https://user-images.githubusercontent.com/78002737/106804327-e1ed0a80-662a-11eb-908f-9420a03cdb33.png)

Display the wordcount in the command prompt from success file in the following way.

![image](https://user-images.githubusercontent.com/78002737/106811263-b28ecb80-6633-11eb-9508-280b955c4b00.png)

Code explanation of task1 : frequency of WordCount

In mapper function we are splitting the sentences into words and getting the tokens.
In Reducer function checking the frequency of these tokens

![image](https://user-images.githubusercontent.com/78002737/106809934-e79a1e80-6631-11eb-97b6-0f3ec598d0cf.png)

Filter only the words that start with A using the following command 

![image](https://user-images.githubusercontent.com/78002737/106806269-5759da80-662d-11eb-8123-e997bc6245db.png)

checking the respective output in HUE

![image](https://user-images.githubusercontent.com/78002737/106806418-8ff9b400-662d-11eb-80ae-3ebe19b1cced.png)

Code explanation of Words that starts with A

In mapper function we are splitting the sentences into words and filtering the words with A.

![image](https://user-images.githubusercontent.com/78002737/106807208-845abd00-662e-11eb-8e2e-824cadd3852f.png)

Identifying the prime numbers using map reduce with the below highlighted command

![image](https://user-images.githubusercontent.com/78002737/106807778-2bd7ef80-662f-11eb-8237-a098f5ba8763.png)

Checking the respective output in HUE

![image](https://user-images.githubusercontent.com/78002737/106807991-6cd00400-662f-11eb-9997-9a7568998459.png)

Code explanation of finding prime numbers using Map reducer

In mapper I have removed duplicates and in reducer I have implemented the prime number logic

![image](https://user-images.githubusercontent.com/78002737/106808585-3050d800-6630-11eb-9396-ae484b19f525.png)

![image](https://user-images.githubusercontent.com/78002737/106808551-25964300-6630-11eb-854c-c20f3284b0b7.png)









