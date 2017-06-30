If you want to manage table it's very simple here is an example : 


<code>


<?php
$Args = array(
	'Select' => array('id'=>'users.id','email'=>'email','first_name'=>'first_name','last_name'=>'last_name'),
	'From' => array('users'),

	'Where' => array(),

	'Join' => array(),

	'Module'=> array('Users','Manage users'),

	'Operations' => array('edit','delete'),

	'THead' => array('ID', 'Email', 'First name', 'Last name' , 'Operations'),

	'Files' => array(),

				),

	'UPLOADFIELDS' => array()

	);


$Tables = new Tables();


$DATATABLE = $Tables->GET($Args);
?>
</code>

