## Organization for Frontend Components
- Root
    - App
        - [ Main Component ]

## If logged out
- `/`
    - `SplashContent`
        - `LoginForm`
        - `SignUpForm`
- `/login`
    - `LoginForm`

## If Logged in
- `/`
    - `TopNav`
        - `SearchBar`
        - `UserInfo`
    - `SideNav`
        - `ChannelIndex`
            - `ChannelIndexItem`
        - `DirectMessageIndex`
            - `DirectMessageIndexItem`
- `/message/:id`
    - `MessageIndex`
        - `MessageHeader`
        - `MessageIndexItem`
- `/browse-channels`
    - `ChannelIndex`
        - `ChannelIndexItem`

## Modals
- signUp
- thread
- userProfile