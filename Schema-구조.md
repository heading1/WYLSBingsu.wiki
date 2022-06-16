# UML Preview
<img width="800" alt="Untitled (1)" src="https://user-images.githubusercontent.com/83265848/174078122-625d1fe2-c9dd-45be-a5ed-b03fb4a4e95a.png">

## User Schema

```javascript
   email: {
      type: String,
      required: true,
    },
    nickName: {
      type: String,
      required: true,
    },
    password: {
      type: String,
      required: true,
    },
    userType: {
      type: String,
      required: false,
    },
    refreshToken: {
      type: new Schema(
        {
          kakao: String,
          github: String,
          google: String,
        },
        { _id: false }
      ),
      required: false,
    }

```
## Article Schema
```javascript
 
    uniqueNumber: {
      type: String,
      required: true,
    },
    content: {
      type: String,
      required: true,
    },
    nickName: {
      type: String,
      required: true,
    },
    toppingImage: {
      type: String,
      required: true,
    }

```
