## User Model

### Properties
<ul> 
<li>ID</li>
<li>Username (unique) - Made In Register, Accessed through Profile</li>
<li>Email (unique) - Made In Register, Accessed through Profile</li>
<li>password - Made In Register</li>
<li>balance - defaults to 0.00</li>
</ul>

### Associations
hasMany 'Transaction' as "transactions"
