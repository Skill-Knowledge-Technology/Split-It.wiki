## Participates Model

Defines relationship between Transactions and non-Owner Users

### Properties
<ul>
<li>transactionID: ID of Transaction (PK) </li>
<li>participantID: ID of user who is listed on a participant (PK) </li>
<li>participantTotal: how much does the user owe in this particular transaction </li>
<li>isPaid: boolean saying if participant has paid the owner</li>
</ul>

### Associations/References
Both transactionID and participantID are foreign keys referring to Users and Transaction models <br>
Primary key of this model is (transactionID, participantID)