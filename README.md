# 👤 UserSettingsProto alpha-v0.0.4
- This Protobuf was developed to update user friend and like relationships and store information for rendering(avatar status, visibility, location sharing, etc.) in the Fancian Map within the user's account settings.

## RPC service
- 5.1.2 Update user profile API ➡️ UpdateUserProfile
  - ReqUserProfile
    - username [string]
    - name [string]
    - profile_photo [string]
- 5.1.5 Add friend API ➡️ AddFriend
  - ReqFriend
    - friend_id [uint64]
- 5.1.6 Delete friend API ➡️ DeleteFriend
  - ReqFriend
    - friend_id [uint64]
- 5.1.7 Like User API ➡️ LikeUser
  - ReqLike
    - like_id [uint64]
- 5.1.8 Dislike user API ➡️ DislikeUser
  - ReqLike
    - like_id [uint64]
- 5.1.10 Update Avatar Stauts API ➡️ UpdateAvatarStatus
  - ReqAvatarStatus
    - avatar_status [uint32]
- 5.1.11 Update Visibilty API ➡️ UpdateVisibility
  - ReqVisibility
    - avatar_status [uint32]
- 5.1.12 Update Location Sharing API ➡️ UpdateLocationSharing
  - ReqLocationSharing
    - location_sharing [uint32]
- 5.1.14 Get active status API ➡️ GetUserActiveStatus
  - ReqGetUserActiveStatus
    - user_id [uint64]
- 5.1.15 Get multi users' active status API ➡️ GetUserListActiveStatus
  - ReqGetUserListActiveStatus
    - user_id [repeated uint64]
- 5.1.16 Update active status API ➡️ UpdateUserActiveStatus
  - ReqUpdateUserActiveStatus
    - active_status [uint32]
- 5.1.17 Block user API ➡️ BlockUser
  - ReqBlock
    - block_id[uint64]
- 5.1.18 Cancel block user API ➡️ CancelBlockUser
  - ReqBlock
    - block_id[uint64]

## Installation protobuf
```shell
sudo apt install protobuf-compiler  # Ubuntu

# Install Go Plugin for Protobuf
go install google.golang.org/protobuf/cmd/protoc-gen-go@latest
go install google.golang.org/grpc/cmd/protoc-gen-go-grpc@latest
```

## Build
```shell
chmod +x generate.sh
./generate.sh
```

## Add git submodule
```shell
git submodule init
git submodule add https://gitlab.com/fancian/UserSettingsProto
```



## Version
- alpha-v0.0.1
  - 5.1.2, 5.1.5 ~ 5.1.8, 5.1.10 ~ 5.1.12 gRPC Service
- alpha-v0.0.2
  - Adding 5.1.14 Get User Active Status service and 5.1.15 Get multi user's activity status
- alpha-v0.0.3
  - Adding 5.1.16 Update active status API
- alpha-v0.0.4
  - Adding 5.1.17 Block user API and 5.1.18 Cancel block user API