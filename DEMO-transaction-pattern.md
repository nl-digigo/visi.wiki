DEMO considers an organisation as a system of social actors working together to achieve results (products and / or services) for the organisation. A human being is the only social actor we know. DEMO always considers human beings responsible for what happens in an organisation. Collaboration takes place in transactions involving two actors:
1. the initiator, who wants something (the result);
2. the executor, who accomplishes the result.

A transaction has three phases, 1) Order Phase, 2) Execution Phase and 3) Result Phase. Order Phase is a conversation in which actors try to reach agreement on the product to be produced. During Execution Phase the product and / or service of the transaction is being produced. Result Phase is a conversation in which the actors try to reach agreement on the produced product.

![phases of DEMO transaction pattern](https://github.com/bimloket/visi/blob/master/WIKI%20docs/phases-of-a-transaction.png)

The sequence of actions request, promise, state and accept leads to a successful transaction. This sequence is also called "happy flow".

![DEMO transaction pattern](https://github.com/bimloket/visi/blob/master/WIKI%20docs/DEMO-transaction-pattern.gif)

After the action request or a state the flow is extended with two discussions. The actions (events) are displayed by squares. The actions are: request, decline, quit, promise, state, reject, stop, accept.

An action creates a fact, which is displayed with a circle. The transaction has reached a certain state: requested, declined, quitted, promised, stated, rejected, stopped, accepted.

The executor may not be able to execute the request. The executor declines the request. The transaction is in a state of discussion in which the actors talk to each other to agree. (A discussion state is indicated by a white circle with double black border.)

Usually the actors agree, and this results into a (modified) request and a promise.
When no agreement is reached the initiator quits the transaction. The transaction has reached a final state, but failed.

Something comparable happens after a state by the executor. The initiator may not accept the product and / or service. The initiator rejects the product. The transaction is in a state of discussion in which the actors talk to each other to agree.

Usually the actors agree, and this results into a (modified) state and a accept.
When no agreement is reached the executor stops the transaction. The transaction has reached a final state, but failed.

IMAGE

A complete transaction pattern arises when we also take into account the fact that actors can revoke their primary actions (request, promise, state, accept). The initiator can declare a revoke request and revoke accept. The executor can always declare a revoke promise and revoke state. A revoke must be followed by an allow or a refuse. An allow changes the state of the transaction. An allow of a revoke request changes the state of the transaction into "initiated". An allow of a revoke promise changes the state of the transaction into "requested". An allow of a revoke state changes the state of the transaction into "promised". An allow of a revoke accept changes the state of the transaction into "stated".

A refuse doesn't change the state of the transaction.

Four examples illustrate this.

The result has already been accepted and then a shortcoming is detected. If the transaction is already accepted and the acceptance is revoked, because something is not true to the result (and the revocation is allowed), the transaction will be rejected via the state declared in the discussion state. It may therefore be that the transaction still fails and stops in the state, but much more often, the players agree on a modified result. Formally, the state is also revoked and allowed, so that the trafficking action is promised in the state and the executor will create a customized result. If the revocation is not allowed, the transaction will continue to be accepted.

The result has already been accepted and the initiator thinks he wants something else. If the transaction is already accepted and the initiator thinks he wants something else and the revocation is allowed, the transaction will be completely reversed and the initiator will make a custom request.

The transaction is promised and the executor thinks that he / she can not / can meet the request. If the transaction is promised in the state and the executor revokes the promise and this is allowed, an altered request is made to resubmit through the discussion state. If the actors cannot agree, the initiator revokes his request and the transaction has failed.