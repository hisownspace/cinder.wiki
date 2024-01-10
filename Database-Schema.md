### Database Schema
![cinder-db](https://github.com/hisownspace/cinder/assets/61633951/e087e4bf-b3b7-44e0-9e94-179c7d911753)

```
Table matches {
  selected_user_id integer [primary key]
  selecting_user_id integer [primary key]
  created_at timestamp
}

Table users {
  id integer [primary key]
  username varchar
  role varchar
  created_at timestamp
}

Table profile_images {
  id integer [primary key]
  user_id integer
  image_url varchar
}

Table messages {
  id integer [primary key]
  content varchar
  sender_id integer
  recipient_id integer
  created_at timestamp
  updated_at timestamp
}

Ref: profile_images.user_id > users.id

Ref: users.id < matches.selecting_user_id
Ref: users.id < matches.selected_user_id

Ref: users.id < messages.sender_id
Ref: users.id < messages.recipient_id
```