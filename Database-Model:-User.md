## User Model

### Properties
<ul> 
<li>ID</li>
<li>name - Made In Register, Accessed through Profile</li>
<li>email - Made In Register, Accessed through Profile</li>
<li>password - Made In Register</li>
<li>phone number - Made/Accessed through Profile</li>
<li>balance - defaults to 0.00</li>
</ul>

### Associations
hasMany 'Transaction' as "transactions"
