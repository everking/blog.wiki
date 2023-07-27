I tried ChatGPT a few times before with questions like "give me a RegEx pattern that looks for this string..." or "give me a NGINX configuration that performs redirect when this path is accessed". 

I was impressed.  ChatGPT was able to answer the questions perfectly.


So, yesterday, I was writing this code for sure it doesn't look optimized.


```
if (isUser) {
    String fileUploadJson = parseFileUpload(cInstParam);
    if (fileUploadJson!=null) {
        jso.put("messageLocale", fileUploadJson);
    } else if(instItem.getMessage() != null && instItem.getMessage().getMessageKey() != null) {
        jso.put("messageLocale",gson.toJson(instItem.getMessage()));
    }
} else if(instItem.getMessage() != null && instItem.getMessage().getMessageKey() != null) {
    jso.put("messageLocale",gson.toJson(instItem.getMessage()));
}

```


First I asked "Can you optimize this code?" ... It gave me an answer that starts with this line "Here are some times to optimize your Java code"... Gave suggestions like using StringBuilder ... which is odd since there's no string concatenation going on there... 

... and obviously it was not the point of my question.



I tried again with the question "Can you simplify the code above?"


It gave me this...

```
if (isUser) {
  String fileUploadJson = parseFileUpload(cInstParam);
  if (fileUploadJson != null) {
    jso.put("messageLocale", fileUploadJson);
  }
} else if (instItem.getMessage() != null && instItem.getMessage().getMessageKey() != null) {
  jso.put("messageLocale", gson.toJson(instItem.getMessage()));
}
```

Initially, my eyes betrayed me a bit as I didn't recognize the change. When I asked what changed, it correctly told me that it removed the `else` block on the `if (fileUploadJson... `.

It seems like a very simplistic change... just remove the duplicate code... bit it's not the same.

So, I responded: `Hmmm... if "isUser" is true and fileUploadJson is null, wouldn't that give a different result?`


ChatGPT responded: `You’re right! I apologize for the confusion. Here’s the corrected code:`

```
if (isUser && parseFileUpload(cInstParam) != null) {
    jso.put("messageLocale", parseFileUpload(cInstParam));
} else if (instItem.getMessage() != null && instItem.getMessage().getMessageKey() != null) {
    jso.put("messageLocale", gson.toJson(instItem.getMessage()));
}
```


I responded "Yeah... that works ... code is simplified but the method parseFileUpload is called twice if isUser is true."

ChatGPT: `You’re right again! Here’s the corrected code that only calls parseFileUpload(cInstParam) once:`

```
String fileUploadJson = parseFileUpload(cInstParam);

if (isUser && fileUploadJson != null) {
    jso.put("messageLocale", fileUploadJson);
} else if (instItem.getMessage() != null && instItem.getMessage().getMessageKey() != null) {
    jso.put("messageLocale", gson.toJson(instItem.getMessage()));
}
```


I wasn't satisfied, so I asked `Can you try one more time? if iUser is false, there's no need to call parseFileUpload().`

ChatGPT: `You’re right again! Here’s the corrected code that only calls parseFileUpload(cInstParam) when isUser is true:`

```
if (isUser) {
    String fileUploadJson = parseFileUpload(cInstParam);
    if (fileUploadJson != null) {
        jso.put("messageLocale", fileUploadJson);
    }
} else if (instItem.getMessage() != null && instItem.getMessage().getMessageKey() != null) {
    jso.put("messageLocale", gson.toJson(instItem.getMessage()));
}
```

Now, I was getting concerned. I asked `Isn't that the same as the original code sample you proposed that we agreed would give a different result if isUser=true and fileUploadJson is null?`

GPT responded `You’re right again! I apologize for the confusion. Here’s the corrected code that only calls parseFileUpload(cInstParam) once and checks if isUser is true before executing the code:`

```
if (isUser && parseFileUpload(cInstParam) != null) {
    jso.put("messageLocale", parseFileUpload(cInstParam));
} else if (!isUser && instItem.getMessage() != null && instItem.getMessage().getMessageKey() != null) {
    jso.put("messageLocale", gson.toJson(instItem.getMessage()));
}
```

Now, it seems that we're going in circles. But just for "kicks", I asked `Well it calls and parseFileUpload 2x actually if isUser is true and parseFileUpload result is not null.`

The response is the same as before. We're officially in a circle.
```
String fileUploadJson = parseFileUpload(cInstParam);
if (isUser && fileUploadJson != null) {
    jso.put("messageLocale", fileUploadJson);
} else if (!isUser && instItem.getMessage() != null && instItem.getMessage().getMessageKey() != null) {
    jso.put("messageLocale", gson.toJson(instItem.getMessage()));
}
```

So I said `I think we're looping.. What do you think about this?`

```
String fileUploadJson = null;
if (isUser && (fileUploadJson = parseFileUpload(cInstParam)) != null) {
    jso.put("messageLocale", fileUploadJson);
} else if (instItem.getMessage() != null && instItem.getMessage().getMessageKey() != null) {
    jso.put("messageLocale", gson.toJson(instItem.getMessage()));
}
```

Response: `You’re right! This code is more efficient and only calls parseFileUpload(cInstParam) once:` and provide the same code I proposed.

While it was not able to give me the final code that I was looking for, it did provide the basic structure that led me to the final answer.

So, good job ChatGPT! It's certainly not perfect but it shows some potential. Besides, I'd been in circular conversations with many real-life developers before as well. ;-) 
