See release changes [here](https://github.com/pipaslot/Mediator/wiki/Release-notes-and-breaking-changes).

## Motivation
This library was built to achieve the following goals:
- Decouple service references for data and processing logic (define actions and handlers).
- Monitor activities executed through the mediator (via middlewares)
- Provide pre-processing and post-processing rules (via middlewares)
- Use CQRS principles: Segregate responsibilities for Requests/Queries and Messages/Commands with own monitoring, post-processing, and pre-processing rules
- Build simple communication protocol for Blazor WASM application without duty to write and maintain API
- Strongly typed and object-oriented communication across HTTP
- Share data contracts between client and server to avoid duplicate definitions and maintenance API of contracts
- Provide interface with unified behavior on the client and as well on the server-side
- Ability to call another action from handlers or middlewares and their chaining. (We recommend using it wisely)
- Executing operations as async but with the ability to await for at least status type or for the result
- Provide result collection in mediator response to provide additional data from middleware execution (Usefull for user notifications or validation errors processed by the client as side effects)

## Library structure
This library was since version 4 split into two NuGet packages.
**Pipaslot.Mediator** 
- Core logic and interfaces defining mediator as service, actions, handlers, middlewares 
- `IServiceCollection` extension `.AddMediator()` providing registration for actions, handlers and middlewares

**Pipaslot.Mediator.Http**
- Services with logic for serialization and transferring via HTTP 
- Provide mediator overload `.AddMediatorClient()` which sends actions to the server endpoint by default instead of searching for handlers to execute locally
- Provide mediator overload `.AddMediatorServer()` which converts HTTP content back to mediator action executes Server-side mediator and executes handlers
- `IApplicationBuilder` extension `.UseMediator() registering mediator as middleware for ASP.NET Core request pipeline

## Glossary
- **Mediator** - Service represented by interface `IMediator` executing Actions and providing a response with status and results.
- **Action** - Top-level abstraction for data incoming into the mediator and describing expected results after successful processing. We can logically split the actions into two concepts with more specific names _Request_ and _Message_. We can define our own custom action types and name them by our preferences, but they will have to use either the concept of Request or Message
- **Message** - Implementation of `IMessage` or `IMediatorAction` action type processed by a handler where no result is expected in the mediator response. The mediator will provide only the status of whether the handler was processed successfully.
- **Request** - Implementation of `IRequest<TResult>` or `IMediatorAction<TResult>` action type processed by a handler where the result is expected after successful processing.
- **Response** - Result wrapper providing status whether the processing was successful, Result for Request, and Results from middlewares
- **Result collection** - Collection of objects attached by middlewares or returned from handlers. The mediator supports specifying in the pipeline that actions can be handled by multiple handlers. In that case, all handler execution results will be added to this collection. 
- **Result** - Single structure is only taken from Result collection with type matching `TResult` type defined in `IRequest<TResult>` or `IMediatorAction<TResult>`. Returns the first occurrence if multiple objects of the same type are in the Result collection.
- **Handler** - Top-level abstraction for action execution. The handlers can de be divided by their concept into Message handlers and Request handlers.
- **Message handler** - Implementation of`IMessageHandler<in TRequest>` or `IMediatorHandler<TRequest>` executing message without result provided by method `Handle`
- **Request handler** - Implementation of`IRequestHandler<in TRequest, TResponse>` or `IMediatorHandler<TRequest, TResponse>` executing request and providing result by method `Handle`
- **Pipeline** - Middleware collection applied by custom conditions.
- **Middleware** - Class wrapping handler executions similar to ASP.NET Core middleware wrapping request execution. Provide the ability to define multiple pre-processing and post-processing logic. The Middlewares are not Action-specific.
- **Context** - Data structure handed over across middlewares aggregating results in Result collection and all errors occurred or handled in the pipeline.
- **Facade**(IMediatorFacade) - It is a service providing capabilities from all Mediator services. Can be used to access the Context, Notification Provider (appends notification as an independent result), and the Mediator itself.
- **Feature** - Strongly typed structure that may be added to the Context. Used for communication between different middlewares.
