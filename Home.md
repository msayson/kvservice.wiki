## kvservice

kvservice is a simple key-value service developed to demonstrate various failure recovery strategies for distributed systems, and to compare each strategy's relative advantages and disadvantages.

A client-server API abstracts away from server-side implementation details, allowing us to choose from any number of distributed solutions.  There isn't necessarily one best solution, as different system designs may be more appropriate depending on the requirements around availability, consistency, and failure tolerance.

For example, a shared Google document may prioritize availability over consistency, and allow multiple clients to write to the same document simultaneously, simply storing each person's changes so that they can fix merge conflicts themselves.  However, a financial records system may be more concerned for data consistency, and allow simultaneous read operations but only one write operation at a time for a given record.