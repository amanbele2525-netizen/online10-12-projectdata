# **AWS (Aman)**



\# to find list of uploaded files



import json

import boto3



client = boto3.client('s3')

sourcebucket= 'online10-12-s3-lambda1'



def list\_objects\_from\_s3():

&#x20;   response = client.list\_objects(Bucket='{}'.format(sourcebucket))

&#x20;   for file in response\['Contents']:

&#x20;       print(file\['Key'])

&#x20;



def lambda\_handler(event, context):

&#x20;   list\_objects\_from\_s3()



================================================================================================================================================



##### **# write code on lambda and move the file from source to destination and delete source files**



import json

import boto3



client = boto3.client('s3')

sourcebucket = 'online10-12-s3-lambda1'

destinationbucket = 'online10-12-s3-lamda-destination'





def list\_objects\_from\_s3():

&#x20;   files = \[]

&#x20;   response = client.list\_objects(Bucket='{}'.format(sourcebucket))

&#x20;   for file in response\['Contents']:

&#x20;       files.append(file\['Key'])

&#x20;   return files





def copy\_to\_destination\_bucket(file):

&#x20;   response = client.copy\_object(

&#x20;   Bucket='{}'.format(destinationbucket),

&#x20;   CopySource='/{}/{}'.format(sourcebucket,file),

&#x20;   Key='{}'.format(file),

)



def delete\_from\_source\_bucket(file):

&#x20;   response = client.delete\_object(

&#x20;   Bucket='{}'.format(sourcebucket),

&#x20;   Key='{}'.format(file),

)









def lambda\_handler(event, context):

&#x20;   list\_of\_files = list\_objects\_from\_s3()

&#x20;   for file in list\_of\_files:

&#x20;       copy\_to\_destination\_bucket(file)

&#x20;       delete\_from\_source\_bucket(file)

&#x20;   print("done")



=============================================================================================================================================



##### **We have file in S3 and that file has different departments data i.e IT/HR/Admin dept,**

##### **first we read the IT records data from S3 and then again write that data in S3 by using lambda \& while writing i want to do operation(filter operation) only records should be filter (fetch)**



import json

import boto3

import csv



client = boto3.client("s3")

bucketname = 'fileread-demo-online1012'

filename = 'empsal\_part\_buck.csv.csv'



def download\_file\_from\_s3():

&#x20;   try:

&#x20;       client.download\_file('{}'.format(bucketname), '{}'.format(filename), '/tmp/{}'.format(filename))

&#x20;   except Exception as e:

&#x20;       print(e)



def read\_content():

&#x20;   try:

&#x20;       with open('/tmp/{}'.format(filename))as fp:

&#x20;           r = csv.DectReader(fp)

&#x20;           data = list(r)

&#x20;       return(data)

&#x20;   except Exception as e:

&#x20;       print(e)



def filter\_IT\_records(fdata):

&#x20;   it\_records = \[]

&#x20;   try:

&#x20;       for row in fdata:

&#x20;           if row\['dept'] == 'IT':

&#x20;               it\_records.append(row)

&#x20;   except Exception as e:

&#x20;       print(e)

&#x20;   return it\_records



def create\_file\_into\_temp(records):

&#x20;   try:

&#x20;       with open('/tmp/it\_emp.csv','w') as fp:

&#x20;           w = csv.DictWriter(fp,fieldnames=records\[0].keys())

&#x20;           w.writeheader()

&#x20;           w.writerows(records)

&#x20;   except Exception as e:

&#x20;       print(e)







def upload\_to\_s3():

&#x20;   try:

&#x20;       client.upload\_file('/tmp/it\_emp.csv', '{}'.format(bucketname), 'it\_emp.csv')

&#x20;       return True

&#x20;   except Exception as e:

&#x20;       print(e)

&#x20;       return False





def lambda\_handler(event, context):

&#x20;   try:

&#x20;       download\_file\_from\_s3()

&#x20;       data = read\_content()

&#x20;       records = filter\_IT\_records(data)

&#x20;       create\_file\_into\_temp(records)

&#x20;       status = upload\_to\_s3()

&#x20;       if status:

&#x20;           print("successfully uploaded")

&#x20;       else:

&#x20;           print("Failed")

&#x20;   except Exception as e:

&#x20;       print(e)

=======================================================================================



#### **Database to s3**

#### **i.e Read file from SQL workbench and paste it in S3**





import json

import boto3

import pymysql

import csv



s3 = boto3.client('s3')



host='online-10-12.cd44q4kwez7g.ap-south-1.rds.amazonaws.com'

user='admin'

passwd='Admin#2026'

db='company'

port=3306



s3bucketname = 'online1012-rds-to-s3'

outputfilename = 'empdb.csv'



def create\_file\_tmp(data):

&#x20;   try:

&#x20;       with open("/tmp/emp.csv","w") as fp:

&#x20;           writer = csv.writer(fp)

&#x20;           writer.writerow(\['id','name','salary'])

&#x20;           writer.writerows(data)

&#x20;   except Exception as e:

&#x20;       print(e)

&#x20;       return None





def connect\_to\_db():

&#x20;   try:

&#x20;       conn = pymysql.connect(host=host,port=port,user=user,password=passwd,database=db)

&#x20;       cur =  conn.cursor()

&#x20;       return conn,cur

&#x20;   except Exception as e:

&#x20;       print("ERROR: Unexpected error")

&#x20;       print(e)

&#x20;       return None



def read\_contenct\_from\_db():

&#x20;   try:

&#x20;       conn,cur = connect\_to\_db()

&#x20;       query = ("select \* from emp")

&#x20;       content = cur.fetchall()

&#x20;       return content

&#x20;   except Exception as e:

&#x20;       print("ERROR: Unexpected error")

&#x20;       print(e)

&#x20;       return None



def upload\_to\_s3():

&#x20;   try:

&#x20;       s3.upload\_file('/tmp/emp.csv', s3bucketname, outputfilename)

&#x20;       print("file uploaded successfully")

&#x20;       return True

&#x20;   except Exception as e:

&#x20;       print(e)

&#x20;



def lambda\_handler(event, context):

&#x20;   data = read\_contenct\_from\_db()

&#x20;   create\_file\_tmp(data)

&#x20;   upload\_to\_s3()



====================================================================

#### 

#### **Database to s3**

#### **Now Read file from s3 and paste in SQL workbench**



import json

import boto3

import pymysql

import csv

s3 = boto3.client('s3')



host='online1012.cxwk22uy2jg8.ap-south-1.rds.amazonaws.com'

user='admin'

passwd='Admin#2026'

db='company'

port=3306

s3bucketname = 'online1012-rds-to-s3'

outputfilename = 'empdb.csv'





def connect\_to\_db():

&#x20;   try:

&#x20;       conn = pymysql.connect(host=host,port=port,user=user,password=passwd,database=db)

&#x20;       cur =  conn.cursor()

&#x20;       return conn,cur

&#x20;   except Exception as e:

&#x20;       print("ERROR: Unexpected error: Could not connect to MySql instance.")

&#x20;       print(e)

&#x20;       return None





def download\_from\_s3():

&#x20;   try:

&#x20;       s3.download\_file(s3bucketname, outputfilename, '/tmp/{}'.format(outputfilename))

&#x20;       print("downloaded successfully")

&#x20;       return True

&#x20;   except Exception as e:

&#x20;       print(e)



&#x20;

def read\_from\_tmp():

&#x20;   try:

&#x20;       with open('/tmp/{}'.format(outputfilename), 'r') as fp:

&#x20;           content = csv.DictReader(fp)

&#x20;           data = list(content)

&#x20;       return data



&#x20;   except Exception as e:

&#x20;       print(e)



def insert\_into\_db(conn,cur,fdata):

&#x20;   try:

&#x20;       for data in fdata:

&#x20;           query = "insert into emp values({},'{}','{}')".format(data\['id'], data\['name'], data\['city'])

&#x20;           cur.execute(query)

&#x20;           conn.commit()

&#x20;       print("Records inserted successfully")

&#x20;   except Exception as e:

&#x20;       print(e)



def lambda\_handler(event, context):

&#x20;   conn,cur = connect\_to\_db()

&#x20;   download\_from\_s3()

&#x20;   data = read\_from\_tmp()

&#x20;   insert\_into\_db(data)



**==========================================================================================**





\#

