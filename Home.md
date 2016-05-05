Codeigniter With MongoDB

<p>1.install the any Server ex-Wamp,LEMP</p>
<p>2.install MongoDB latest version</p>
<p>3. Download the mongo file and put into the www ot html directory</p>
<p>4.Create MongoDb database and set the username and password by using Command prompt using this query</p>
  <p> use admin                           //using admin database</p>
 <p> db.createUser({user: "yourname", pwd: "yourpassword",roles: [ { role:"userAdminAnyDatabase", db: "admin" } ]})</p>

<p>5.Configure the mongo/application/config/Mongo_db according to your MongoDB credential that you set jut now</p>
<p>6.if your mongo file and mongoDB is not working then----install php extension for the MongoDB so MOngoDB can    
  understand communicate the respective programming language.</p>
<p>7.Model do  all the operation with the MogoDB so our all the query for the database operation goes to the 
mongo/application/model/yourpage.php</p>



