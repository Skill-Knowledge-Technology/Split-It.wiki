## Model: Transaction

model for group payment process. Initiated by a user. Other users join. 

### Properties
<ul>
<li>ID</li>
<li>status - paid or unpaid</li>
<li>date</li>
<li>location - default as NULL</li>
<li>total</li>
<li>participants - an array of id's representing users that are participating in a transaction</li>
</ul>


### Associations
belongsTo 'User' as "createdBy" w/ foreignKey = userID