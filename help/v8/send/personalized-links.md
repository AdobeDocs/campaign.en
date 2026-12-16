---
title: Track personalized links
description: Learn how to track personalized links in emails
feature: Personalization
role: User
level: Beginner
exl-id: d0e00b40-e7dd-4484-b37c-fd3f3ac70fda
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/db52FJQfk-8DNGpeaGfqvs-SSXNbgngxpqUNzWqNfrc'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 13af5358-448e-5a4a-850b-0db592bb0f8f
    internal-label: Personalization
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
---
# Track personalized links {#tracking-personalized-links}

>[!BEGINSHADEBOX]

**On this page:** Learn how to write pre-processing instructions, understand URL detection, encode URL parameters, and loop with foreach so that you can have Adobe Campaign track the links that contain personalization in your email content.

>[!ENDSHADEBOX]

The links in email content that contain personalization need specific syntax to be tracked.

Using JavaScript in email content (HTML or Text) allows you to generate and send dynamic content to the recipients, with two limitations:

* The script cannot access the database directly (SQL functions and API functions are not available),
* Adobe Campaign must be able to detect URLs so that links can be tracked.

## Pre-processing instructions {#pre-processing-instructions}

You can add specific pre-processing instructions to script the URL and track it. These instructions must be written in JavaScript and start with `<%@`.

For example:

```html
<%@ value object="myObject" xpath="@myField" %>
```

This instruction retrieves the value of the `myField` field from the `myObject` object.

## URL detection {#url-detection}

For tracking detection, Adobe Campaign embeds [Tidy](https://www.html-tidy.org/) to parse the HTML source and detect the pattern. It lists all the URLs of the content so that they can be tracked individually. Adobe Campaign uses Tidy again to replace the URL (`http://myurl.com`) with a URL pointing to the Adobe Campaign redirection server.

For example, in the initial content: `http://myurl.com/a.php?name=<%=escapeUrl(recipient.lastName)%>` is replaced for one particular recipient with: `http://emailing.customer.com/r/?id=h617791,71ffa3,71ffa8&p1=CustomerName`

Where:

* "h" means HTML content (or "t" for text content).
* 617791 is the message ID / broadLog ID (hexadecimal).
* 71ffa3 is the NmsDelivery ID (hexadecimal).
* 71ffa8 is the NmsTrackingUrl ID (hexadecimal).
* p1, p2, and so on, are all the parameters to substitute in the URL.

### Example of non-detection {#non-detection-example}

`<%= getURL("http://mynewsletter.com") %>` works and sends the actual content of the web page via email to the recipients. But none of the links are tracked. The reason for this is that the MTA executes `"<%=getURL(..."` for each email before sending. It can be different for each recipient, so Adobe Campaign cannot know the URLs for tracking and assign them a tag ID.

When the page to download is the same for all recipients, the best practice is to use:

```html
<%@ include url="http://mynewsletter.com" %>
```

In that case, the page is downloaded during the analysis, before the tracking detection. It allows Adobe Campaign to discover the links, assign a tag ID, and track them.

### Recommended pattern {#recommended-pattern}

After processing `<%@` instructions, the URL to be tracked should have the following syntax:

```xml
<a href="http://myurl.com/a.php?param1=aaa&param2=<%=escapeUrl(recipient.xxx)%>&param3=<%=escapeUrl(recipient.xxx)%>">
```

>[!IMPORTANT]
>
>All other patterns are not supported by Adobe and should be avoided to prevent potential security gaps.

## URL parameters {#url-parameters}

To ensure that personalized URLs are tracked correctly, you must use the `escapeUrl()` function or the appropriate encoding method for the parameters in your URLs.

**Example:**

```xml
<a href="http://myurl.com/a.php?name=<%=escapeUrl(recipient.lastName)%>">Click here</a>
```

This will ensure that the personalized parameter is correctly encoded and tracked by Adobe Campaign.

## Looping with `<%@ foreach %>` {#foreach}

The `<%@ foreach %>` instruction allows you to iterate over arrays of objects loaded in the delivery to track individual links related to the objects.

### Syntax

```html
<%@ foreach object="myObject" xpath="myLink" index="3" item="myItem" %>
  <!-- Content to repeat -->
<%@ end %>
```

**Parameters:**

* **`object`**: Name of the object to start from (typically an extra script object, but can be a delivery)
* **`xpath`** (optional): XPath of the collection to loop on. Default is ".", meaning the object is the array to loop on
* **`index`** (optional): If xpath is not "." and object is an array itself, item index of object (starts at 0)
* **`item`** (optional): Name of a new object accessible with `<%@ value %>` inside the foreach loop. Default is the link name in the schema

### Example

In the delivery properties/personalization, load an array of articles and a relation table between recipient and articles.

You can display links to these articles with individual tracking:

```html
<%@ foreach object="articleList" item="article" %>
  <a href="http://example.com/article.jsp?id=<%@ value object="article" xpath="@id" %>">
    <%@ value object="article" xpath="@title" %>
  </a>
<%@ end %>
```

This allows Adobe Campaign to track which specific article each recipient clicked, rather than just tracking that an article link was clicked.

## Best practices {#best-practices}

* Always use the `escapeUrl()` function for dynamic URL parameters
* Use `<%@ foreach %>` when you need to track individual items in collections
* Test the tracking before sending your delivery to ensure all links work correctly
* Verify that personalized links are correctly formatted in the delivery content
* Check the tracking logs to confirm that personalized parameters are being captured correctly

## Related topics {#related-topics}

* [Learn how to configure tracked links](tracked-links.md)
* [Learn how to configure URL tracking options](url-tracking.md)
* [Learn how to add personalization fields](personalization-fields.md)

