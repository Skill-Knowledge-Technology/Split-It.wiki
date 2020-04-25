## Friendship Model

### Properties
<ul>
<li>requesterID: ID of user who originally sent friend request </li>
<li>addresseeID: ID of user who received friend request</li>
<li>friendshipStatus: integer representing current status of friendship (0 = blocked, 1 = pending, 2 = friends)
</ul>

### Associations/References
Both requesterID and addresseeID are foreign keys referring to userID in Users model. <br>
Primary key of this model is (requesterID, addresseeID)