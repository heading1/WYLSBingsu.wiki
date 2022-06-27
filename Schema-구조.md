# UML Preview
<img width="1306" alt="Untitled (2)" src="https://user-images.githubusercontent.com/83265848/174200896-139fc779-3174-4f65-8de5-ce1380331a91.png">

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
          base: String,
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
