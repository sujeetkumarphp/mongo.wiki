<h1>Codeigniter With MongoDB</h1>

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
mongo/application/models/yourpage.php</p>


<h2> Query for MongoDB</h2>
<h3>For insert</h3>
<p>$this->mongo_db->insert('admin', $data = array("email"=>"test@gamil.com","facebook"=>"sujeet@facebook.com","skype"=>"skype@gmail.com"));</p>
<h3>For  Update</h3>
$id=new MongoId('5727482a0dd7286b9d3bfd5d');
<p>$this->mongo_db->where(array("_id"=>$id))->set('email', 'sujeet@gmail.com')->update('admin');</p>
<h3>For  delete</h3>
<p>  $id=new MongoId('5727482a0dd7286b9d3bfd5d'); </p>
      
<p> <$this->mongo_db->where(array("_id"=>$id))->delete('admin');</p>
<h3>For  select</h3>
<p>$query= $this->mongo_db->select(array('email', 'facebook','skype'))->get('admin');
return  $query; // for displaying the content into view page </p>

<h2> Accessing the MOngoDB content into the codeigniter view page</h2>



                  <p>      <?php foreach($data1 as $post);?>,</p>
                         <p>   <?php echo $post['_id'];?></p>
                          <p>  <?php echo $post['email];?></p>
                          <p>  <?php echo $post['facebook'];?></p>
                           <p>  <?php echo $post['skype'];?></p>

<h2>Current Issue </h2>
<p>aggregate with $lookup expression is working fine with the MongoDB command Prompt with the command</p>
<p>db.superusere.aggregate([{$lookup:{from:"users",localField:"ref",foreignField:"_id",as:"userdetail"}}])</p>

<p>result:</p>
 { "_id" : ObjectId("5727034d49b20aec0f44f566"), "name" : "sujeet", "contact" : "99456644", "ref" : 1, "userdetail" : [ { "_id" : 1, "name" : "Sarah C." } ] }
{ "_id" : ObjectId("5727036849b20aec0f44f567"), "name" : "shiva", "contact" : "99456644", "ref" : 2, "userdetail" : [ { "_id" : 2, "name" : "sujeet" } ] }

but same operation is not working with Codeigniter  


<h2>Work to be done in Cod-igniter with MOngoDB </h2>
<p>aggregate with $lookup expression should be written for the Join operation in the codeigniter with MongoDB</p>
<p> please look the mongo library for the aggregate function and correct as per our requirement (path : mono/application/libraries/Mongo_Db.php</p>

Please contribute to the project for improvement








