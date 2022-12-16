## `pixnode.types.loginCredential`

Contains essential information to pass Pixiv identity validation and user information.

### Definition

```typescript
class loginCredential {
    access_token: string;
    refresh_token: string;
    expire_time: number;
    user: accountInformation;
}
```

### Example

```javascript
{
    access_token: '_Wl0###################WbZy5LdUr-o8NZkzbi6o',
    refresh_token: 'P#########################################8',
                                    // Keep this secret! Refresh token doesn't appear to change when session is refreshed or created
    expire_time: 1648021956,        // UNIX timestamp indicating when the access token will expire
    user: new pixNode.types.userInformation()
}
```

## `pixnode.types.accountInformation`

Subclass of [`pixNode.types.userInformation`](#pixnodetypesuserinformation), contains detail information of current logged in user.

### Definition

```typescript
class accountInformation extends userInformation {
    mail: string;
    is_premium: boolean;
    x_restrict: number;
    language: string;
}
```

### Example

```javascript
{
    uid: '26####96',            //User ID
    name: 'potatopotat0',       //Nickname
    account: 'potatopotat0',    //Account name
    mail: '#########@##.com',   //Email address for the user
    is_premium: true,           // true for premium user
                                // false for normal user
    x_restrict: 0,              // 0 for no adult content
                                // 1 for R-18 allowed
                                // 2 for R-18G allowed
    language: 'English'
}
```

## `pixnode.types.userInformation`

Contains basic user information like user id or account name.

### Definition

```typescript
class userInfomation {
    uid: number,
    name: string,
    account: string
}
```

### Example

```javascript
{
    uid: '26####96',            //User ID
    name: 'potatopotat0',       //Nickname
    account: 'potatopotat0',    //Account name
}
```

## `pixnode.types.tag`

Contains name of a tag in Japanese and its corresponding translated name.

Language of translated name is controlled by [`pixNode.types.accountInformation.language`](#pixnodetypesaccountinformation).

### Definition

```typescript
class tag {
    name: string,
    translated_name: string
}
```

### Example

```javascript
{
    name: "初音ミク",
    translated_name: "Hatsune Miku"
}
```

## `pixnode.types.illustration`

### Definition

```typescript
 class illustration {
    id: number;               // Illustration ID
    title: string;            // Illustration title
    type: string;             // Illustration type: illustration, manga or novel
    caption: string;          // Illustration description
    restrict: number;         // 
    user: userInformation;    // Creator information
    tags: Array<tag>;         // Illustration tags
    create_date: string;      // Create date in ISO format (YYYY-MM-DDThh:mm:ss+hh:ss), for example 2022-03-20T18:37:35+09:00
    page_count: number;       // How many pages (images) does the illustration have in total
    sanity_level: number;     // Possibly R-18G?
    x_restrict: number;       // R-XX rating
    is_bookmarked: boolean;   // Whether the illustration is bookmarked by current user or not
}
```