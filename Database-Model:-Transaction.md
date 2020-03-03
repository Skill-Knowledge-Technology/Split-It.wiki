## Model: Transaction

model for group payment process. Initiated by a user. Other users join. 

### Properties
<ul>
<li>ID</li>
<li>date</li>
<li>total</li>
</ul>


### Associations
belongsTo 'User' as "createdBy" w/ foreignKey = userID