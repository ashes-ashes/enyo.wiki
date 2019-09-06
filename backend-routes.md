## HTML
* `GET` `/` `StaticPagesController#root`

* `new` – `/session/new`
* `new` - `/user/new/`

## API Endpoints
## **`users`**
* `GET` `/api/users`
* `POST` `/api/users`

## **`session`**
* `POST` `/api/session` - sign in
* `DELETE` `/api/session` - log out

## **`servers`**
* `GET` `/api/servers/:id` - gets a server
* `POST` `/api/servers` - creates a server
* `PATCH` `/api/servers/:id` - edits a server
* `DELETE` `/api/servers/:id` - deletes a server


## **`channels`**
* `GET` `/api/channels/:id` - gets a channel
* `POST` `/api/channels` - creates a channel
* `PATCH` `/api/channels/:id` - edits a channel
* `DELETE` `/api/channels/:id` - deletes a channel

## **`messages`**
* `GET` `/api/messages/:id` - gets a message
* `POST` `/api/channels/:channel_id/messages` - posts a message
* `PATCH` `/api/messages/:id` - edits a message
* `DELETE` `/api/messages/:id` - deletes a message

## **`memberships`**
* `POST` `/api/servers/:server_id/memberships` - creates a membership
* `DELETE` `/api/servers/:server_id/memberships` - deletes a membership

## **`channel_memberships`**
* `POST` `/api/channels/:channel_id/memberships` - creates a channel membership
* `DELETE` `/api/channels/:channel_id/memberships` - deletes a channel membership