**Summer-Training-TRCS102**
# TRCS102-Daily-Diary
# Day 1
# HTML – HyperText Markup Language

## 1. Introduction to HTML

HTML stands for **HyperText Markup Language**. It is the standard markup language used to create and design web pages. HTML describes the structure of a webpage using different elements and tags.

HTML is used to:
- Create the structure of websites.
- Add headings, paragraphs, images and links.
- Create tables and lists.
- Design forms for collecting user information.
- Organize webpage content.

### Basic HTML Structure

```html
<!DOCTYPE html>
<html>
<head>
    <title>My First Webpage</title>
</head>
<body>
    <h1>Welcome to HTML</h1>
    <p>This is my first webpage.</p>
</body>
</html>
```

**Explanation:**
- `<!DOCTYPE html>` – Defines the document as HTML5.
- `<html>` – Root element of an HTML document.
- `<head>` – Contains information about the webpage.
- `<title>` – Defines the title displayed in the browser tab.
- `<body>` – Contains the visible content of the webpage.
- `<h1>` – Defines the main heading.
- `<p>` – Defines a paragraph.

---

## 2. HTML Elements

An HTML element consists of an opening tag, content and a closing tag.

**Syntax:**

```html
<tagname>Content goes here</tagname>
```

**Example:**

```html
<p>This is an HTML paragraph.</p>
<h1>This is a heading.</h1>
```

**Types of HTML Elements:**

1. **Block-level Elements:** These elements start on a new line and generally take up the available width.

   Examples: `<div>`, `<p>`, `<h1>`, `<section>`.

2. **Inline Elements:** These elements do not start on a new line and occupy only the required space.

   Examples: `<span>`, `<a>`, `<strong>`, `<em>`.

3. **Empty Elements:** These elements do not require closing tags.

   Examples: `<br>`, `<hr>`, `<img>`, `<input>`.

---

## 3. HTML Tags

HTML tags are keywords enclosed within angle brackets (`< >`). They tell the browser how to display and organize content.

**Example:**

```html
<h1>HTML Tutorial</h1>
<p>Learning HTML is easy.</p>
<br>
<hr>
```

**Common HTML Tags:**

| Tag | Description |
|---|---|
| `<html>` | Defines an HTML document |
| `<head>` | Contains webpage information |
| `<title>` | Defines webpage title |
| `<body>` | Contains visible content |
| `<h1>` to `<h6>` | Defines headings |
| `<p>` | Defines a paragraph |
| `<br>` | Inserts a line break |
| `<hr>` | Creates a horizontal line |
| `<a>` | Creates a hyperlink |
| `<img>` | Displays an image |
| `<div>` | Defines a division |
| `<span>` | Defines an inline section |

---

## 4. HTML Headings

HTML provides six levels of headings, from `<h1>` to `<h6>`. The `<h1>` tag represents the most important heading, while `<h6>` represents the least important heading.

**Example:**

```html
<!DOCTYPE html>
<html>
<body>

<h1>This is Heading 1</h1>
<h2>This is Heading 2</h2>
<h3>This is Heading 3</h3>
<h4>This is Heading 4</h4>
<h5>This is Heading 5</h5>
<h6>This is Heading 6</h6>

</body>
</html>
```

**Output:**

# Heading 1
## Heading 2
### Heading 3
#### Heading 4
##### Heading 5
###### Heading 6

---

## 5. HTML Paragraphs

The `<p>` tag is used to define paragraphs in HTML. It helps organize text into separate sections and improves readability.

**Example:**

```html
<!DOCTYPE html>
<html>
<body>

<h1>About HTML</h1>

<p>HTML stands for HyperText Markup Language.</p>

<p>It is used to create the structure of web pages.</p>

<p>HTML is easy to learn and understand.</p>

</body>
</html>
```

**Important Paragraph Tags:**

| Tag | Description |
|---|---|
| `<p>` | Defines a paragraph |
| `<br>` | Inserts a line break |
| `<hr>` | Creates a horizontal line |
| `<pre>` | Displays preformatted text |

---

## 6. HTML Formatting Tags

HTML formatting tags are used to change the appearance or meaning of text. They help make important information bold, italic, underlined or highlighted.

**Common Formatting Tags:**

| Tag | Description |
|---|---|
| `<b>` | Displays bold text |
| `<strong>` | Defines important text |
| `<i>` | Displays italic text |
| `<em>` | Emphasizes text |
| `<u>` | Underlines text |
| `<mark>` | Highlights text |
| `<small>` | Displays smaller text |
| `<del>` | Displays deleted text |
| `<ins>` | Displays inserted text |
| `<sub>` | Displays subscript text |
| `<sup>` | Displays superscript text |

**Example:**

```html
<!DOCTYPE html>
<html>
<body>

<p><b>This is bold text.</b></p>

<p><strong>This is important text.</strong></p>

<p><i>This is italic text.</i></p>

<p><em>This is emphasized text.</em></p>

<p><u>This is underlined text.</u></p>

<p><mark>This is highlighted text.</mark></p>

<p><small>This is small text.</small></p>

<p><del>Old Price: ₹1000</del></p>

<p><ins>New Price: ₹800</ins></p>

<p>Water Formula: H<sub>2</sub>O</p>

<p>Mathematics: X<sup>2</sup></p>

</body>
</html>
```

---

## 7. HTML Quotations

HTML provides special tags to display quotations and references.

**Important Quotation Tags:**

1. `<blockquote>` – Used for long quotations taken from another source.
2. `<q>` – Used for short inline quotations.
3. `<abbr>` – Defines an abbreviation.
4. `<cite>` – Defines the title of a creative work.
5. `<address>` – Provides contact information.

**Example:**

```html
<!DOCTYPE html>
<html>
<body>

<h2>HTML Quotations</h2>

<p>Short quotation:</p>
<q>Practice makes a person perfect.</q>

<p>Long quotation:</p>
<blockquote>
    HTML is the foundation of web development.
    It helps create the structure of web pages.
</blockquote>

<p>
    <abbr title="HyperText Markup Language">HTML</abbr>
    is used to create web pages.
</p>

<p>Book Name: <cite>Learning HTML</cite></p>

<address>
    Contact: abc@example.com<br>
    City: Ludhiana, Punjab
</address>

</body>
</html>
```

---

## 8. HTML Comments

Comments are used to write notes or explanations inside HTML code. They are not displayed in the browser.

**Syntax:**

```html
<!-- This is an HTML comment -->
```

**Example:**

```html
<!DOCTYPE html>
<html>
<body>

<!-- This is the main heading -->
<h1>Welcome to My Website</h1>

<!-- This is a paragraph -->
<p>HTML is easy to learn.</p>

</body>
</html>
```

**Uses of Comments:**
- Explain the code.
- Make code easier to understand.
- Help developers organize their work.
- Temporarily disable code during testing.

---

## 9. HTML Colors

HTML colors are used to change the appearance of text, backgrounds and borders. Colors can be specified using color names, hexadecimal values, RGB and HSL values.

**Common Color Methods:**

1. Color Names – Red, Blue, Green, Yellow.
2. HEX – Example: `#FF0000`.
3. RGB – Example: `rgb(255, 0, 0)`.
4. HSL – Example: `hsl(0, 100%, 50%)`.

**Example:**

```html
<!DOCTYPE html>
<html>
<body>

<h1 style="color: red;">Red Heading</h1>

<p style="color: blue;">Blue Paragraph</p>

<p style="color: #008000;">Green Text Using HEX</p>

<h2 style="color: rgb(255, 0, 0);">
    RGB Red Color
</h2>

<p style="background-color: yellow;">
    This paragraph has a yellow background.
</p>

<div style="background-color: lightblue; padding: 15px;">
    This is a colored division.
</div>

</body>
</html>
```

**Note:** CSS is generally recommended for styling colors in modern websites.

---

## 10. HTML Lists

HTML lists are used to display information in an organized way. There are three main types of lists.

### A. Ordered List

An ordered list displays items in a numbered sequence. It uses the `<ol>` tag.

**Example:**

```html
<!DOCTYPE html>
<html>
<body>

<h2>Programming Languages</h2>

<ol>
    <li>HTML</li>
    <li>CSS</li>
    <li>JavaScript</li>
    <li>PHP</li>
</ol>

</body>
</html>
```

### B. Unordered List

An unordered list displays items using bullets. It uses the `<ul>` tag.

**Example:**

```html
<!DOCTYPE html>
<html>
<body>

<h2>Fruits</h2>

<ul>
    <li>Apple</li>
    <li>Banana</li>
    <li>Mango</li>
    <li>Orange</li>
</ul>

</body>
</html>
```

### C. Description List

A description list is used to display terms and their descriptions. It uses `<dl>`, `<dt>` and `<dd>` tags.

**Example:**

```html
<!DOCTYPE html>
<html>
<body>

<h2>Web Development</h2>

<dl>
    <dt>HTML</dt>
    <dd>Used to create webpage structure.</dd>

    <dt>CSS</dt>
    <dd>Used to style web pages.</dd>

    <dt>JavaScript</dt>
    <dd>Used to add interactivity.</dd>
</dl>

</body>
</html>
```

---

## 11. HTML Tables

HTML tables are used to organize data in rows and columns. The `<table>` tag creates a table.

**Important Table Tags:**

| Tag | Description |
|---|---|
| `<table>` | Creates a table |
| `<tr>` | Defines a table row |
| `<th>` | Defines a table heading |
| `<td>` | Defines a table data cell |
| `<caption>` | Defines a table title |
| `<thead>` | Groups the header content |
| `<tbody>` | Groups the body content |
| `<tfoot>` | Groups the footer content |

**Example:**

```html
<!DOCTYPE html>
<html>
<head>
    <title>Student Table</title>
</head>
<body>

<h2>Student Information</h2>

<table border="1">
    <caption>Student Details</caption>

    <tr>
        <th>Roll No.</th>
        <th>Name</th>
        <th>Course</th>
        <th>Marks</th>
    </tr>

    <tr>
        <td>101</td>
        <td>Baljinder</td>
        <td>B.Tech CSE</td>
        <td>85</td>
    </tr>

    <tr>
        <td>102</td>
        <td>Dilpreet</td>
        <td>B.Tech CSE</td>
        <td>90</td>
    </tr>

    <tr>
        <td>103</td>
        <td>Simran</td>
        <td>BCA</td>
        <td>88</td>
    </tr>

</table>

</body>
</html>
```

**Output Table:**

| Roll No. | Name | Course | Marks |
|---|---|---|---|
| 101 | Baljinder | B.Tech CSE | 85 |
| 102 | Dilpreet | B.Tech CSE | 90 |
| 103 | Simran | BCA | 88 |

### Table Attributes

- `border` – Adds a border to the table.
- `colspan` – Combines multiple columns.
- `rowspan` – Combines multiple rows.

**Example of Colspan and Rowspan:**

```html
<table border="1">
    <tr>
        <th colspan="2">Student Details</th>
    </tr>
    <tr>
        <td>Name</td>
        <td>Baljinder</td>
    </tr>
    <tr>
        <td rowspan="2">Course</td>
        <td>B.Tech</td>
    </tr>
    <tr>
        <td>CSE</td>
    </tr>
</table>
```

---

# Day 2
## 12. HTML Media Tags

HTML media tags are used to add multimedia content such as audio, video and external media files to a webpage. They make websites more interactive and user-friendly.

### Important HTML Media Tags

| Tag | Description |
|---|---|
| `<audio>` | Adds audio files to a webpage |
| `<video>` | Adds video files to a webpage |
| `<source>` | Specifies multiple media sources |
| `<track>` | Adds subtitles or captions to video |
| `<iframe>` | Embeds another webpage or external content |
| `<embed>` | Embeds external content |
| `<object>` | Embeds external resources |

### A. HTML Audio Tag

The `<audio>` tag is used to add sound or music to a webpage.

**Example:**

```html
<!DOCTYPE html>
<html>
<head>
    <title>Audio Example</title>
</head>
<body>

<h2>HTML Audio Example</h2>

<audio controls>
    <source src="music.mp3" type="audio/mpeg">
    Your browser does not support the audio tag.
</audio>

</body>
</html>
```

**Audio Attributes:**

- `controls` – Displays audio controls.
- `autoplay` – Starts playing automatically, subject to browser policies.
- `loop` – Repeats the audio.
- `muted` – Mutes the audio.
- `preload` – Specifies how the audio should be loaded.

### B. HTML Video Tag

The `<video>` tag is used to display video files on a webpage.

**Example:**

```html
<!DOCTYPE html>
<html>
<head>
    <title>Video Example</title>
</head>
<body>

<h2>HTML Video Example</h2>

<video width="400" height="300" controls>
    <source src="video.mp4" type="video/mp4">
    Your browser does not support the video tag.
</video>

</body>
</html>
```

**Video Attributes:**

- `controls` – Displays play, pause and volume controls.
- `width` – Sets video width.
- `height` – Sets video height.
- `autoplay` – Plays video automatically, subject to browser policies.
- `loop` – Repeats the video.
- `muted` – Mutes the video.
- `poster` – Displays an image before the video starts.

### C. HTML Source Tag

The `<source>` tag specifies different media files for audio and video elements.

**Example:**

```html
<video controls width="400">
    <source src="video.mp4" type="video/mp4">
    <source src="video.webm" type="video/webm">
    Your browser does not support video.
</video>
```

### D. HTML Track Tag

The `<track>` tag is used to add subtitles or captions to video and audio content.

**Example:**

```html
<video controls width="400">
    <source src="video.mp4" type="video/mp4">

    <track
        src="subtitles.vtt"
        kind="subtitles"
        srclang="en"
        label="English">
</video>
```

### E. HTML Iframe Tag

The `<iframe>` tag is used to display another webpage or external content inside the current webpage.

**Example:**

```html
<!DOCTYPE html>
<html>
<body>

<h2>HTML Iframe Example</h2>

<iframe
    src="https://www.example.com"
    width="500"
    height="300"
    title="Example Website">
</iframe>

</body>
</html>
```

---

## 13. HTML Map Tag

The HTML `<map>` tag is used to define an image map. An image map is an image containing clickable areas that link to different webpages or locations.

The `<map>` tag works together with the `<area>` tag.

### Important Map Tags

| Tag | Description |
|---|---|
| `<map>` | Defines an image map |
| `<area>` | Defines a clickable area inside an image |
| `<img>` | Displays the image used for the image map |

### Syntax

```html
<img src="image.jpg" usemap="#workmap">

<map name="workmap">
    <area shape="rect" coords="34,44,270,200"
          href="page1.html" alt="First Area">
</map>
```

### Example of HTML Image Map

```html
<!DOCTYPE html>
<html>
<head>
    <title>HTML Image Map</title>
</head>
<body>

<h2>HTML Image Map Example</h2>

<p>Click on different parts of the image.</p>

<img src="computer.jpg"
     alt="Computer Setup"
     width="400"
     height="300"
     usemap="#computermap">

<map name="computermap">

    <area shape="rect"
          coords="34,44,270,200"
          href="monitor.html"
          alt="Monitor">

    <area shape="circle"
          coords="300,230,30"
          href="mouse.html"
          alt="Mouse">

</map>

</body>
</html>
```

**Explanation:**

- `<img>` – Displays the image.
- `usemap` – Connects the image to an image map.
- `<map>` – Defines the image map.
- `name` – Gives a name to the image map.
- `<area>` – Defines a clickable region.
- `shape` – Specifies the shape of the clickable area.
- `coords` – Specifies the coordinates of the clickable area.
- `href` – Specifies the destination link.
- `alt` – Provides alternative text.

### Types of Shapes in HTML Map

| Shape | Description |
|---|---|
| `rect` | Creates a rectangular clickable area |
| `circle` | Creates a circular clickable area |
| `poly` | Creates a polygon-shaped clickable area |
| `default` | Represents the remaining image area |

### Example of Different Shapes

```html
<map name="examplemap">

    <!-- Rectangular Area -->
    <area shape="rect"
          coords="20,20,150,100"
          href="rectangle.html"
          alt="Rectangle">

    <!-- Circular Area -->
    <area shape="circle"
          coords="200,100,50"
          href="circle.html"
          alt="Circle">

    <!-- Polygon Area -->
    <area shape="poly"
          coords="250,20,300,50,280,120"
          href="polygon.html"
          alt="Polygon">

</map>
```

**Uses of HTML Image Maps:**

1. To create clickable areas on images.
2. To link different parts of an image to different webpages.
3. To create interactive diagrams.
4. To create navigation using images.
5. To provide interactive maps and illustrations.

---
# Day 3
## 15. HTML Link Tag

The HTML `<link>` tag is used to establish a relationship between the current HTML document and an external resource. It is mostly used to connect external CSS files, favicons and other resources.

The `<link>` tag is placed inside the `<head>` section of an HTML document. It is an empty tag, which means it does not require a closing tag.

### Syntax

```html
<link rel="relationship" href="file-path">
```

### Important Attributes of Link Tag

| Attribute | Description |
|---|---|
| `rel` | Specifies the relationship between the current document and the linked resource |
| `href` | Specifies the URL or path of the resource |
| `type` | Specifies the media type of the linked resource |
| `media` | Specifies the media or device for which the resource is designed |
| `sizes` | Specifies the size of icons |

### A. Linking an External CSS File

The `<link>` tag is commonly used to connect an external CSS stylesheet with an HTML document.

**Example:**

```html
<!DOCTYPE html>
<html>
<head>
    <title>Link Tag Example</title>

    <link rel="stylesheet" href="style.css">

</head>
<body>

    <h1>Welcome to HTML</h1>
    <p>This webpage uses external CSS.</p>

</body>
</html>
```

**CSS File (style.css):**

```css
body {
    background-color: lightblue;
}

h1 {
    color: blue;
}
```

### B. Adding a Favicon

A favicon is a small icon displayed in the browser tab next to the webpage title.

**Example:**

```html
<!DOCTYPE html>
<html>
<head>
    <title>My Website</title>

    <link rel="icon" href="logo.png" type="image/png">

</head>
<body>

    <h1>Welcome to My Website</h1>

</body>
</html>
```

### C. Linking Google Fonts

The `<link>` tag can also be used to connect external font resources.

**Example:**

```html
<head>
    <link rel="preconnect" href="https://fonts.googleapis.com">

    <link href="https://fonts.googleapis.com/css2?family=Roboto&display=swap"
          rel="stylesheet">
</head>
```

**Uses of Link Tag:**

1. To connect external CSS files.
2. To add favicons to websites.
3. To connect external fonts.
4. To improve webpage styling.
5. To load external resources.

---

## 16. HTML Form Tag

The HTML `<form>` tag is used to create forms that collect information from users. It allows users to enter data such as names, email addresses, passwords, phone numbers and other details.

HTML forms are commonly used for:
- User registration.
- Login pages.
- Contact forms.
- Feedback forms.
- Online applications.
- Search forms.

### Syntax

```html
<form action="submit.php" method="post">

    <!-- Form elements -->

</form>
```

### Important Form Attributes

| Attribute | Description |
|---|---|
| `action` | Specifies where the form data will be submitted |
| `method` | Specifies how form data is sent (GET or POST) |
| `target` | Specifies where to display the response |
| `autocomplete` | Enables or disables automatic form completion |
| `enctype` | Specifies how form data is encoded |
| `novalidate` | Disables built-in form validation |

### A. HTML Input Tag

The `<input>` tag is used to create different types of input fields in a form.

**Common Input Types:**

| Input Type | Description |
|---|---|
| `text` | Accepts text |
| `password` | Accepts password |
| `email` | Accepts email address |
| `number` | Accepts numeric values |
| `radio` | Allows selection of one option from a group |
| `checkbox` | Allows selection of multiple options |
| `date` | Allows selection of a date |
| `file` | Allows uploading a file |
| `submit` | Submits the form |
| `reset` | Resets form values |
| `tel` | Accepts telephone numbers |
| `url` | Accepts website URLs |

**Example:**

```html
<input type="text" placeholder="Enter your name">
<input type="email" placeholder="Enter your email">
<input type="password" placeholder="Enter your password">
<input type="number" placeholder="Enter your age">
<input type="date">
<input type="file">
```

### B. HTML Label Tag

The `<label>` tag defines a label for an input field. It helps users understand what information they need to enter.

**Example:**

```html
<label for="name">Full Name:</label>
<input type="text" id="name">
```

### C. HTML Textarea Tag

The `<textarea>` tag is used to create a multi-line text input field.

**Example:**

```html
<label for="message">Message:</label>

<textarea id="message" rows="4" cols="30">
</textarea>
```

### D. HTML Select and Option Tags

The `<select>` tag creates a dropdown list, while the `<option>` tag defines the available choices.

**Example:**

```html
<label for="course">Select Course:</label>

<select id="course" name="course">
    <option value="btech">B.Tech</option>
    <option value="bca">BCA</option>
    <option value="mca">MCA</option>
    <option value="bba">BBA</option>
</select>
```

### E. HTML Radio Button

Radio buttons allow users to select only one option from a group.

**Example:**

```html
<p>Select Gender:</p>

<input type="radio" id="male" name="gender" value="Male">
<label for="male">Male</label>

<input type="radio" id="female" name="gender" value="Female">
<label for="female">Female</label>
```

### F. HTML Checkbox

Checkboxes allow users to select one or more options.

**Example:**

```html
<p>Select Your Skills:</p>

<input type="checkbox" id="html" name="skills" value="HTML">
<label for="html">HTML</label>

<input type="checkbox" id="css" name="skills" value="CSS">
<label for="css">CSS</label>

<input type="checkbox" id="js" name="skills" value="JavaScript">
<label for="js">JavaScript</label>
```

### G. HTML Button Tag

The `<button>` tag is used to create clickable buttons.

**Example:**

```html
<button type="submit">Submit</button>

<button type="reset">Reset</button>

<button type="button">Click Me</button>
```

### Complete HTML Registration Form Example

```html
<!DOCTYPE html>
<html>
<head>
    <title>Registration Form</title>
</head>
<body>

<h2>Student Registration Form</h2>

<form action="submit.php" method="post">

    <label for="name">Full Name:</label><br>
    <input type="text" id="name" name="fullname"
           placeholder="Enter your name" required>
    <br><br>

    <label for="email">Email:</label><br>
    <input type="email" id="email" name="email"
           placeholder="Enter your email" required>
    <br><br>

    <label for="password">Password:</label><br>
    <input type="password" id="password" name="password"
           required>
    <br><br>

    <label for="phone">Phone Number:</label><br>
    <input type="tel" id="phone" name="phone">
    <br><br>

    <label for="dob">Date of Birth:</label><br>
    <input type="date" id="dob" name="dob">
    <br><br>

    <p>Gender:</p>

    <input type="radio" id="male" name="gender" value="Male">
    <label for="male">Male</label>

    <input type="radio" id="female" name="gender" value="Female">
    <label for="female">Female</label>
    <br><br>

    <p>Select Your Skills:</p>

    <input type="checkbox" id="html" name="skills[]" value="HTML">
    <label for="html">HTML</label>

    <input type="checkbox" id="css" name="skills[]" value="CSS">
    <label for="css">CSS</label>

    <input type="checkbox" id="js" name="skills[]" value="JavaScript">
    <label for="js">JavaScript</label>
    <br><br>

    <label for="course">Select Course:</label><br>

    <select id="course" name="course">
        <option value="">Select Course</option>
        <option value="BTech">B.Tech</option>
        <option value="BCA">BCA</option>
        <option value="MCA">MCA</option>
    </select>
    <br><br>

    <label for="address">Address:</label><br>

    <textarea id="address" name="address"
              rows="4" cols="30"
              placeholder="Enter your address"></textarea>
    <br><br>

    <label for="photo">Upload Photo:</label><br>
    <input type="file" id="photo" name="photo">
    <br><br>

    <button type="submit">Register</button>
    <button type="reset">Reset</button>

</form>

</body>
</html>
```

### Difference Between GET and POST Methods

| GET Method | POST Method |
|---|---|
| Sends data through the URL query string. | Sends data in the request body. |
| Data is visible in the URL. | Data is not displayed in the URL. |
| Suitable for search forms and retrieving data. | Suitable for submitting or creating data. |
| Can be bookmarked with query parameters. | Form submission is not normally bookmarked with its data. |
| Has URL length limitations. | Can send larger amounts of data, subject to server limits. |

**Important:** POST does not automatically make data secure. HTTPS should be used to protect data during transmission.
# Day 4
# CSS – Cascading Style Sheets

## 1. Introduction to CSS

CSS stands for **Cascading Style Sheets**. It is a stylesheet language used to describe the presentation and design of HTML documents.

CSS is used to control the layout, colors, fonts, spacing and overall appearance of web pages.

### Uses of CSS

- To change the background color of a webpage.
- To set font size, style and color.
- To add borders around elements.
- To control margin and padding.
- To create attractive website layouts.
- To make websites responsive for different screen sizes.
- To separate webpage design from HTML structure.

### Basic CSS Syntax

```css
selector {
    property: value;
}
```

**Example:**

```css
h1 {
    color: blue;
    font-size: 30px;
    text-align: center;
}
```

**Explanation:**

- `h1` – Selector.
- `color` – Property.
- `blue` – Value.
- `font-size` – Property.
- `30px` – Value.

---

## 2. Ways to Apply CSS

There are three main ways to apply CSS to an HTML document:

1. Inline CSS
2. Internal CSS
3. External CSS

### A. Inline CSS

Inline CSS is used to apply styles directly to an HTML element using the `style` attribute.

**Example:**

```html
<!DOCTYPE html>
<html>
<body>

<h1 style="color: red; text-align: center;">
    Welcome to HTML
</h1>

<p style="font-size: 20px; color: blue;">
    This is an example of Inline CSS.
</p>

</body>
</html>
```

**Advantages:**
- Easy to use for individual elements.
- Useful for quick styling.
- No separate CSS file is required.

**Disadvantages:**
- Difficult to maintain for large websites.
- Repeating styles increases code.
- Mixes HTML and CSS.

### B. Internal CSS

Internal CSS is written inside the `<style>` tag in the `<head>` section of an HTML document.

**Example:**

```html
<!DOCTYPE html>
<html>
<head>

<style>
    body {
        background-color: lightblue;
    }

    h1 {
        color: red;
        text-align: center;
    }

    p {
        font-size: 18px;
        color: blue;
    }
</style>

</head>
<body>

<h1>Welcome to CSS</h1>
<p>This is an example of Internal CSS.</p>

</body>
</html>
```

**Advantages:**
- Styles can be applied to multiple elements.
- No separate CSS file is needed.
- Useful for single-page websites.

**Disadvantages:**
- Cannot be easily reused across multiple HTML pages.
- Increases the size of the HTML document.

### C. External CSS

External CSS is written in a separate file with a `.css` extension and connected to the HTML document using the `<link>` tag.

**HTML File (index.html):**

```html
<!DOCTYPE html>
<html>
<head>

    <title>External CSS</title>

    <link rel="stylesheet" href="style.css">

</head>
<body>

<h1>Welcome to CSS</h1>

<p>This is an example of External CSS.</p>

</body>
</html>
```

**CSS File (style.css):**

```css
body {
    background-color: lightyellow;
}

h1 {
    color: green;
    text-align: center;
}

p {
    color: blue;
    font-size: 20px;
}
```

**Advantages:**
- Easy to maintain and update.
- One CSS file can be used for multiple webpages.
- Keeps HTML and CSS separate.
- Makes website development organized.

**Disadvantages:**
- Requires an additional CSS file.
- The page may initially appear unstyled if the stylesheet fails to load.

### Difference Between Inline, Internal and External CSS

| Inline CSS | Internal CSS | External CSS |
|---|---|---|
| Written inside an HTML element. | Written inside the `<style>` tag. | Written in a separate `.css` file. |
| Uses the `style` attribute. | Uses the `<style>` element. | Uses the `<link>` tag. |
| Styles a particular element. | Styles elements on one page. | Can style multiple webpages. |
| Difficult to maintain in large projects. | Suitable for single-page styling. | Best for large websites. |

---

## 3. CSS Selectors

CSS selectors are used to select HTML elements that we want to style.

### Types of CSS Selectors

1. Element Selector
2. ID Selector
3. Class Selector
4. Universal Selector
5. Group Selector
6. Descendant Selector
7. Child Selector
8. Attribute Selector

### A. Element Selector

The element selector selects HTML elements using their tag names.

**Example:**

```css
p {
    color: blue;
    font-size: 18px;
}
```

This CSS applies to all `<p>` elements.

### B. ID Selector

The ID selector selects an HTML element using its unique ID. It is represented by the `#` symbol.

**Example:**

```html
<h1 id="heading">Welcome to CSS</h1>
```

```css
#heading {
    color: red;
    text-align: center;
}
```

### C. Class Selector

The class selector selects HTML elements using their class name. It is represented by the dot (`.`) symbol.

**Example:**

```html
<p class="demo">This is first paragraph.</p>
<p class="demo">This is second paragraph.</p>
```

```css
.demo {
    color: green;
    font-size: 20px;
}
```

### D. Universal Selector

The universal selector selects all HTML elements. It is represented by the `*` symbol.

**Example:**

```css
* {
    margin: 0;
    padding: 0;
}
```

### E. Group Selector

The group selector is used to apply the same style to multiple HTML elements. Elements are separated by commas.

**Example:**

```css
h1, h2, p {
    color: blue;
    text-align: center;
}
```

### F. Descendant Selector

The descendant selector selects elements that are inside another specified element.

**Example:**

```css
div p {
    color: red;
}
```

This selects all paragraphs inside a `<div>`, including nested descendants.

### G. Child Selector

The child selector selects only the direct children of a specified element. It uses the `>` symbol.

**Example:**

```css
div > p {
    color: green;
}
```

### H. Attribute Selector

The attribute selector selects HTML elements based on their attributes.

**Example:**

```css
input[type="text"] {
    border: 2px solid blue;
}
```

### CSS Selector Symbols

| Selector | Symbol | Description |
|---|---|---|
| Element | `p` | Selects all paragraph elements |
| ID | `#id` | Selects an element by ID |
| Class | `.class` | Selects elements by class |
| Universal | `*` | Selects all elements |
| Group | `h1, p` | Selects multiple elements |
| Descendant | `div p` | Selects paragraphs inside div |
| Child | `div > p` | Selects direct child paragraphs |
| Attribute | `[type="text"]` | Selects elements by attribute |

---

## 4. CSS Colors

CSS colors are used to change the color of text, backgrounds and borders of HTML elements.

CSS supports different ways to define colors.

### Types of CSS Colors

1. Color Names
2. HEX Values
3. RGB Values
4. RGBA Values
5. HSL Values
6. HSLA Values

### A. Color Names

CSS provides predefined color names such as red, blue, green, yellow, black and white.

**Example:**

```css
h1 {
    color: red;
}

p {
    color: blue;
}
```

### B. HEX Color

HEX stands for Hexadecimal. It represents colors using six hexadecimal digits.

**Example:**

```css
h1 {
    color: #FF0000;
}

p {
    color: #0000FF;
}
```

### C. RGB Color

RGB stands for Red, Green and Blue. Each color value ranges from 0 to 255.

**Example:**

```css
h1 {
    color: rgb(255, 0, 0);
}

p {
    color: rgb(0, 0, 255);
}
```

### D. RGBA Color

RGBA stands for Red, Green, Blue and Alpha. Alpha controls transparency and ranges from 0 to 1.

**Example:**

```css
div {
    background-color: rgba(255, 0, 0, 0.5);
}
```

### E. HSL Color

HSL stands for Hue, Saturation and Lightness.

**Example:**

```css
h1 {
    color: hsl(120, 100%, 50%);
}
```

### F. HSLA Color

HSLA stands for Hue, Saturation, Lightness and Alpha.

**Example:**

```css
div {
    background-color: hsla(240, 100%, 50%, 0.5);
}
```

### CSS Color Properties

| Property | Description |
|---|---|
| `color` | Changes text color |
| `background-color` | Changes background color |
| `border-color` | Changes border color |
| `opacity` | Controls element transparency |

**Complete Example:**

```html
<!DOCTYPE html>
<html>
<head>
<style>

h1 {
    color: red;
}

p {
    color: #0000FF;
    background-color: lightyellow;
}

div {
    background-color: rgb(144, 238, 144);
    border: 2px solid green;
    padding: 20px;
}

</style>
</head>
<body>

<h1>CSS Colors</h1>

<p>This is a colored paragraph.</p>

<div>This is a colored division.</div>

</body>
</html>
```

---

## 5. CSS Margin Property

The CSS `margin` property is used to create space outside an HTML element's border. It separates one element from another.

### Types of Margin Properties

| Property | Description |
|---|---|
| `margin-top` | Adds space above an element |
| `margin-bottom` | Adds space below an element |
| `margin-left` | Adds space to the left |
| `margin-right` | Adds space to the right |
| `margin` | Sets all four margins |

### A. Individual Margin Properties

**Example:**

```css
div {
    margin-top: 20px;
    margin-bottom: 30px;
    margin-left: 40px;
    margin-right: 40px;
}
```

### B. Margin Shorthand Property

The margin shorthand property can set all four sides in one declaration.

**Example 1: All Four Sides**

```css
div {
    margin: 20px;
}
```

**Example 2: Top and Bottom, Left and Right**

```css
div {
    margin: 20px 40px;
}
```

**Example 3: Top, Left and Right, Bottom**

```css
div {
    margin: 10px 20px 30px;
}
```

**Example 4: Top, Right, Bottom and Left**

```css
div {
    margin: 10px 20px 30px 40px;
}
```

### C. Auto Margin

The `auto` value is commonly used to horizontally center a block element with a specified width.

**Example:**

```css
div {
    width: 300px;
    margin: auto;
}
```

### D. Negative Margin

Negative margins can move an element closer to or over another element.

**Example:**

```css
div {
    margin-top: -10px;
}
```

---

## 6. CSS Border Property

The CSS `border` property is used to create a border around HTML elements. It helps define the boundaries of an element.

### Three Main Border Properties

1. Border Width
2. Border Style
3. Border Color

### A. Border Width

The `border-width` property sets the thickness of the border.

**Example:**

```css
div {
    border-width: 5px;
}
```

### B. Border Style

The `border-style` property specifies the style of the border.

**Common Border Styles:**

| Value | Description |
|---|---|
| `solid` | Creates a solid border |
| `dotted` | Creates a dotted border |
| `dashed` | Creates a dashed border |
| `double` | Creates a double border |
| `groove` | Creates a 3D grooved border |
| `ridge` | Creates a 3D ridged border |
| `inset` | Creates an inset border |
| `outset` | Creates an outset border |
| `none` | Removes the border |

**Example:**

```css
h1 {
    border-style: solid;
}

p {
    border-style: dashed;
}
```

### C. Border Color

The `border-color` property is used to set the color of the border.

**Example:**

```css
div {
    border-color: red;
}
```

### D. Border Shorthand Property

The border shorthand property combines width, style and color.

**Syntax:**

```css
border: width style color;
```

**Example:**

```css
div {
    border: 3px solid blue;
}
```

### E. Individual Border Properties

**Example:**

```css
div {
    border-top: 3px solid red;
    border-bottom: 3px dashed blue;
    border-left: 2px dotted green;
    border-right: 4px double black;
}
```

### F. Border Radius

The `border-radius` property is used to create rounded corners.

**Example:**

```css
div {
    border: 2px solid black;
    border-radius: 15px;
}
```

**Complete Border Example:**

```html
<!DOCTYPE html>
<html>
<head>
<style>

.box1 {
    border: 3px solid red;
    padding: 20px;
}

.box2 {
    border: 3px dashed blue;
    padding: 20px;
}

.box3 {
    border: 4px double green;
    border-radius: 10px;
    padding: 20px;
}

</style>
</head>
<body>

<h2>CSS Border Examples</h2>

<div class="box1">Solid Border</div>
<br>

<div class="box2">Dashed Border</div>
<br>

<div class="box3">Double Border with Rounded Corners</div>

</body>
</html>
```

---

## 7. CSS Padding Property

The CSS `padding` property is used to create space between the content of an element and its border.

Padding increases the internal spacing of an element.

### Types of Padding Properties

| Property | Description |
|---|---|
| `padding-top` | Adds space above the content |
| `padding-bottom` | Adds space below the content |
| `padding-left` | Adds space to the left of the content |
| `padding-right` | Adds space to the right of the content |
| `padding` | Sets padding on all four sides |

### A. Individual Padding Properties

**Example:**

```css
div {
    padding-top: 20px;
    padding-bottom: 30px;
    padding-left: 40px;
    padding-right: 40px;
}
```

### B. Padding Shorthand Property

**Example 1: All Four Sides**

```css
div {
    padding: 20px;
}
```

**Example 2: Top and Bottom, Left and Right**

```css
div {
    padding: 10px 20px;
}
```

**Example 3: Top, Left and Right, Bottom**

```css
div {
    padding: 10px 20px 30px;
}
```

**Example 4: Top, Right, Bottom and Left**

```css
div {
    padding: 10px 20px 30px 40px;
}
```

### C. Padding Example

```html
<!DOCTYPE html>
<html>
<head>
<style>

div {
    background-color: lightblue;
    border: 2px solid blue;
    padding: 30px;
}

</style>
</head>
<body>

<h2>CSS Padding Example</h2>

<div>
    This is an example of CSS padding.
    Padding creates space between the text and the border.
</div>

</body>
</html>
```

---

## 8. Difference Between Margin and Padding

Margin and padding are both used to create space around HTML elements, but they work differently.

| Margin | Padding |
|---|---|
| Creates space outside the border. | Creates space inside the border. |
| Separates elements from each other. | Separates content from its border. |
| Background color does not extend into the margin. | Background color normally extends into the padding. |
| Can have negative values. | Cannot have negative values. |
| Does not increase the content area. | Increases the space occupied inside the element. |

### CSS Box Model

The CSS Box Model describes how every HTML element is represented as a rectangular box.

It consists of four parts:

1. Content – Actual text or image inside the element.
2. Padding – Space between content and border.
3. Border – Line surrounding padding and content.
4. Margin – Space outside the border.

**Example:**

```html
<!DOCTYPE html>
<html>
<head>
<style>

.box {
    width: 250px;
    background-color: lightblue;
    padding: 20px;
    border: 5px solid blue;
    margin: 30px;
}

</style>
</head>
<body>

<h2>CSS Box Model</h2>

<div class="box">
    This is the content area of the box model.
</div>

</body>
</html>
```

### Box Model Calculation

By default, the total width of an element is calculated as:

```text
Total Width =
Content Width + Left Padding + Right Padding
+ Left Border + Right Border
+ Left Margin + Right Margin
```

**Example:**

```css
div {
    width: 200px;
    padding: 20px;
    border: 5px solid black;
    margin: 10px;
}
```

Total horizontal space occupied:

```text
200 + 40 + 10 + 20 = 270px
```

Using `box-sizing: border-box;` includes padding and border within the specified width.

```css
div {
    width: 200px;
    box-sizing: border-box;
}
```

---

# Day 5
# CSS – Background, Overflow, Float and Class

## 10. CSS Background Properties

CSS background properties are used to set the background color, image and appearance of HTML elements. They help make webpages more attractive and visually appealing.

### Important Background Properties

| Property | Description |
|---|---|
| `background-color` | Sets the background color |
| `background-image` | Sets an image as the background |
| `background-repeat` | Controls image repetition |
| `background-position` | Sets the position of the background image |
| `background-size` | Specifies the size of the background image |
| `background-attachment` | Controls whether the background scrolls |
| `background` | Shorthand property for background settings |

### A. Background Color

The `background-color` property is used to set the background color of an element.

**Example:**

```html
<!DOCTYPE html>
<html>
<head>
<style>
body {
    background-color: lightblue;
}

h1 {
    background-color: yellow;
}

p {
    background-color: lightgreen;
}
</style>
</head>
<body>

<h1>CSS Background Color</h1>

<p>This paragraph has a green background.</p>

</body>
</html>
```

### B. Background Image

The `background-image` property is used to set an image as the background of an element.

**Example:**

```html
<!DOCTYPE html>
<html>
<head>
<style>
body {
    background-image: url("background.jpg");
}
</style>
</head>
<body>

<h1>Welcome to My Website</h1>

<p>This webpage has a background image.</p>

</body>
</html>
```

### C. Background Repeat

The `background-repeat` property controls whether and how a background image is repeated.

**Values:**

| Value | Description |
|---|---|
| `repeat` | Repeats the image horizontally and vertically |
| `repeat-x` | Repeats the image horizontally |
| `repeat-y` | Repeats the image vertically |
| `no-repeat` | Displays the image only once |
| `space` | Repeats images with spacing between them |
| `round` | Repeats images while adjusting their size |

**Example:**

```css
body {
    background-image: url("flower.png");
    background-repeat: no-repeat;
}
```

### D. Background Position

The `background-position` property is used to set the position of a background image.

**Example:**

```css
body {
    background-image: url("image.jpg");
    background-repeat: no-repeat;
    background-position: center;
}
```

Common values include:

- `left`
- `right`
- `top`
- `bottom`
- `center`

### E. Background Size

The `background-size` property specifies the size of the background image.

**Example:**

```css
body {
    background-image: url("background.jpg");
    background-size: cover;
    background-repeat: no-repeat;
}
```

Common values:

- `auto` – Displays the original image size.
- `cover` – Covers the complete background area.
- `contain` – Fits the complete image inside the background area.

### F. Background Attachment

The `background-attachment` property specifies whether the background image scrolls with the page or remains fixed.

**Example:**

```css
body {
    background-image: url("background.jpg");
    background-attachment: fixed;
}
```

Values:
- `scroll`
- `fixed`
- `local`

### Complete Background Example

```html
<!DOCTYPE html>
<html>
<head>
<title>CSS Background</title>

<style>
body {
    background-image: url("background.jpg");
    background-size: cover;
    background-position: center;
    background-repeat: no-repeat;
    background-attachment: fixed;
}

h1 {
    color: white;
    background-color: rgba(0, 0, 0, 0.5);
    text-align: center;
    padding: 20px;
}
</style>

</head>
<body>

<h1>Welcome to CSS Background Properties</h1>

</body>
</html>
```

---

## 11. CSS Overflow Property

The CSS `overflow` property controls what happens when the content of an element is larger than its specified width or height.

It helps manage content that does not fit inside an element.

### Types of Overflow

| Value | Description |
|---|---|
| `visible` | Content overflows outside the element. This is the default value. |
| `hidden` | Extra content is clipped and not displayed. |
| `scroll` | Adds scrollbars to access extra content. |
| `auto` | Adds scrollbars only when necessary. |

### A. Overflow Visible

The `visible` value allows extra content to appear outside the element.

**Example:**

```html
<!DOCTYPE html>
<html>
<head>
<style>
div {
    width: 200px;
    height: 80px;
    background-color: lightblue;
    overflow: visible;
}
</style>
</head>
<body>

<h2>Overflow Visible</h2>

<div>
    This is a long paragraph. The extra content will be visible outside the box.
</div>

</body>
</html>
```

### B. Overflow Hidden

The `hidden` value hides the extra content that does not fit inside the element.

**Example:**

```css
div {
    width: 200px;
    height: 80px;
    overflow: hidden;
}
```

### C. Overflow Scroll

The `scroll` value displays scrollbars so users can access the extra content.

**Example:**

```css
div {
    width: 200px;
    height: 80px;
    overflow: scroll;
}
```

### D. Overflow Auto

The `auto` value automatically adds scrollbars when the content exceeds the element's dimensions.

**Example:**

```css
div {
    width: 200px;
    height: 80px;
    overflow: auto;
}
```

### Overflow in Horizontal and Vertical Directions

CSS also provides two separate properties:

- `overflow-x` – Controls horizontal overflow.
- `overflow-y` – Controls vertical overflow.

**Example:**

```css
div {
    width: 200px;
    height: 100px;
    overflow-x: hidden;
    overflow-y: auto;
}
```

### Complete Overflow Example

```html
<!DOCTYPE html>
<html>
<head>
<title>CSS Overflow</title>

<style>
.box {
    width: 250px;
    height: 100px;
    border: 2px solid black;
    background-color: lightblue;
    margin-bottom: 20px;
}

.visible {
    overflow: visible;
}

.hidden {
    overflow: hidden;
}

.scroll {
    overflow: scroll;
}

.auto {
    overflow: auto;
}
</style>

</head>
<body>

<h2>CSS Overflow Examples</h2>

<h3>Visible</h3>
<div class="box visible">
    This is a long paragraph to demonstrate the visible overflow property.
</div>

<h3>Hidden</h3>
<div class="box hidden">
    This is a long paragraph to demonstrate the hidden overflow property.
</div>

<h3>Scroll</h3>
<div class="box scroll">
    This is a long paragraph to demonstrate the scroll overflow property.
</div>

<h3>Auto</h3>
<div class="box auto">
    This is a long paragraph to demonstrate the auto overflow property.
</div>

</body>
</html>
```

---

## 12. CSS Float Property

The CSS `float` property is used to position an element to the left or right side of its container. It allows text and inline content to wrap around the floated element.

It is commonly used for placing images beside text.

### Types of Float Values

| Value | Description |
|---|---|
| `left` | Floats the element to the left |
| `right` | Floats the element to the right |
| `none` | Removes floating; default value |
| `inline-start` | Floats the element to the inline start side |
| `inline-end` | Floats the element to the inline end side |

### A. Float Left

The `float: left` property positions an element on the left side of its container.

**Example:**

```html
<!DOCTYPE html>
<html>
<head>
<style>
img {
    float: left;
    width: 150px;
    margin-right: 15px;
}
</style>
</head>
<body>

<h2>Float Left Example</h2>

<img src="flower.jpg" alt="Flower">

<p>
    This is an example of the CSS float left property.
    The image is placed on the left side and the text
    wraps around the image.
</p>

</body>
</html>
```

### B. Float Right

The `float: right` property positions an element on the right side of its container.

**Example:**

```css
img {
    float: right;
    width: 150px;
    margin-left: 15px;
}
```

### C. Float None

The `float: none` property removes floating from an element.

**Example:**

```css
img {
    float: none;
}
```

### D. CSS Clear Property

The `clear` property specifies which sides of an element should not allow floating elements.

**Values:**

| Value | Description |
|---|---|
| `left` | Clears left floating elements |
| `right` | Clears right floating elements |
| `both` | Clears both left and right floating elements |
| `none` | Allows floating elements |

**Example:**

```html
<!DOCTYPE html>
<html>
<head>
<style>
.box1 {
    float: left;
    width: 100px;
    height: 100px;
    background-color: lightblue;
}

.box2 {
    float: right;
    width: 100px;
    height: 100px;
    background-color: lightgreen;
}

.clear {
    clear: both;
}
</style>
</head>
<body>

<div class="box1">Left Box</div>

<div class="box2">Right Box</div>

<div class="clear">
    This content appears below both floated boxes.
</div>

</body>
</html>
```

**Uses of Float Property:**

1. To place images on the left or right side.
2. To allow text to wrap around images.
3. To create simple layouts.
4. To position elements within a container.

**Note:** Modern websites generally use Flexbox and CSS Grid for page layouts instead of float.

---

## 13. CSS Class Selector

A CSS class selector is used to apply the same style to one or more HTML elements. A class is defined using the `class` attribute in HTML and selected using a dot (`.`) in CSS.

### Syntax

**HTML:**

```html
<element class="classname">Content</element>
```

**CSS:**

```css
.classname {
    property: value;
}
```

### A. Creating a Class

**Example:**

```html
<!DOCTYPE html>
<html>
<head>

<style>
.heading {
    color: blue;
    text-align: center;
}

.paragraph {
    color: green;
    font-size: 20px;
}
</style>

</head>
<body>

<h1 class="heading">Welcome to CSS</h1>

<p class="paragraph">This is the first paragraph.</p>

<p class="paragraph">This is the second paragraph.</p>

</body>
</html>
```

### B. Multiple Elements Using One Class

The same class can be applied to different HTML elements.

**Example:**

```html
<!DOCTYPE html>
<html>
<head>
<style>
.demo {
    color: red;
    background-color: lightyellow;
    padding: 10px;
}
</style>
</head>
<body>

<h1 class="demo">CSS Class Example</h1>

<p class="demo">This is a paragraph.</p>

<div class="demo">This is a division.</div>

</body>
</html>
```

### C. Multiple Classes in One Element

An HTML element can have more than one class.

**Example:**

```html
<!DOCTYPE html>
<html>
<head>
<style>
.heading {
    color: blue;
}

.center {
    text-align: center;
}

.large {
    font-size: 30px;
}
</style>
</head>
<body>

<h1 class="heading center large">
    Welcome to HTML and CSS
</h1>

</body>
</html>
```

### D. Difference Between Class and ID

| Class Selector | ID Selector |
|---|---|
| Uses a dot (`.`) symbol in CSS. | Uses a hash (`#`) symbol in CSS. |
| Can be used on multiple elements. | Should be unique within an HTML document. |
| One element can have multiple classes. | An element should have one unique ID. |
| Used for reusable styling. | Used to identify a specific element. |

### Uses of Class Selector

1. To apply common styles to multiple elements.
2. To create reusable CSS designs.
3. To organize webpage styling.
4. To design buttons, cards and navigation bars.
5. To maintain consistent website appearance.

---
## PHP 
# PHP – Hypertext Preprocessor

## 1. Introduction to PHP

PHP stands for **Hypertext Preprocessor**. It is a popular open-source, server-side scripting language used to develop dynamic and interactive websites.

PHP code is executed on the web server, and the generated output is sent to the user's browser as HTML.

### Features of PHP

- PHP is an open-source programming language.
- It is easy to learn and understand.
- PHP is a server-side scripting language.
- It can be embedded inside HTML.
- PHP supports databases such as MySQL.
- PHP is used to create dynamic websites.
- PHP supports object-oriented programming.
- PHP works with different operating systems.

### Uses of PHP

1. Creating dynamic websites.
2. Developing login and registration systems.
3. Connecting websites with databases.
4. Processing HTML forms.
5. Managing sessions and cookies.
6. Creating content management systems.
7. Developing e-commerce websites.

### Example of PHP

```php
<?php
echo "Hello World!";
?>
```

**Output:**

```text
Hello World!
```

---

## 2. Basic PHP Code Structure

PHP code is written inside PHP opening and closing tags.

- `<?php` – Opening PHP tag.
- `?>` – Closing PHP tag.
- `echo` – Displays output on the webpage.
- `;` – Ends a PHP statement.

### Basic Syntax

```php
<?php

// PHP code goes here

?>
```

### PHP with HTML Example

PHP can be written inside an HTML document.

```php
<!DOCTYPE html>
<html>
<head>
    <title>PHP Example</title>
</head>
<body>

<h1>Welcome to PHP</h1>

<?php
echo "Hello! This is my first PHP program.";
?>

</body>
</html>
```

**Output:**

```text
Welcome to PHP
Hello! This is my first PHP program.
```

### Important PHP Rules

1. PHP code starts with `<?php`.
2. PHP statements generally end with a semicolon (`;`).
3. PHP variable names start with the `$` symbol.
4. PHP keywords such as `echo` are case-insensitive, but variable names are case-sensitive.
5. PHP files are saved with the `.php` extension.

---

## 3. PHP Comments

Comments are used to write explanations or notes inside PHP code. They are ignored by the PHP interpreter and are not displayed in the browser.

PHP supports three types of comments:

### A. Single-Line Comment (//)

The `//` symbol is used to write a single-line comment.

**Example:**

```php
<?php

// This is a single-line comment

echo "Hello World!";

?>
```

### B. Single-Line Comment (#)

The `#` symbol can also be used to write a single-line comment.

**Example:**

```php
<?php

# This is also a single-line comment

echo "Welcome to PHP";

?>
```

### C. Multi-Line Comment (/* */)

The `/* */` symbols are used to write comments across multiple lines.

**Example:**

```php
<?php

/*
This is a multi-line comment.
PHP is a server-side language.
It is used to create dynamic websites.
*/

echo "Learning PHP";

?>
```

### Advantages of Comments

- Make code easier to understand.
- Explain the purpose of code.
- Help developers maintain programs.
- Improve code readability.
- Help in debugging and development.

---

## 4. PHP Variables

A variable is a named memory location used to store data values. In PHP, variables are declared using the dollar (`$`) symbol followed by the variable name.

### Syntax

```php
$variable_name = value;
```

### Example

```php
<?php

$name = "Baljinder";
$age = 20;
$city = "Ludhiana";

echo $name;
echo $age;
echo $city;

?>
```

**Output:**

```text
Baljinder
20
Ludhiana
```

### Rules for Declaring PHP Variables

1. A variable must start with the `$` symbol.
2. A variable name must start with a letter or underscore.
3. A variable name cannot start with a number.
4. Variable names can contain letters, numbers and underscores.
5. Variable names are case-sensitive.
6. Variable names cannot contain spaces.

**Valid Variable Names:**

```php
$name = "Baljinder";
$_age = 20;
$student_name = "Simran";
$marks1 = 90;
```

**Invalid Variable Names:**

```php
$1name = "Baljinder";
$student name = "Simran";
```

### A. String Variable

A string variable stores text or characters.

**Example:**

```php
<?php

$name = "Baljinder Kaur";

echo $name;

?>
```

### B. Integer Variable

An integer variable stores whole numbers without decimal points.

**Example:**

```php
<?php

$age = 20;

echo $age;

?>
```

### C. Float Variable

A float variable stores decimal numbers.

**Example:**

```php
<?php

$price = 99.50;

echo $price;

?>
```

### D. Boolean Variable

A Boolean variable stores either `true` or `false`.

**Example:**

```php
<?php

$is_student = true;

var_dump($is_student);

?>
```

**Output:**

```text
bool(true)
```

### E. Array Variable

An array stores multiple values in a single variable.

**Example:**

```php
<?php

$fruits = array("Apple", "Banana", "Mango");

echo $fruits[0];

?>
```

**Output:**

```text
Apple
```

### F. NULL Variable

A NULL variable represents a variable with no value.

**Example:**

```php
<?php

$name = NULL;

var_dump($name);

?>
```

**Output:**

```text
NULL
```

---

## 5. PHP Data Types

PHP supports different types of data for storing information.

### Main PHP Data Types

| Data Type | Description | Example |
|---|---|---|
| String | Stores text | `"Hello"` |
| Integer | Stores whole numbers | `100` |
| Float | Stores decimal numbers | `10.50` |
| Boolean | Stores true or false | `true` |
| Array | Stores multiple values | `array(10,20,30)` |
| Object | Stores objects created from classes | `$student` |
| NULL | Represents no value | `NULL` |
| Resource | Holds a reference to an external resource | File or database connection |

### Example

```php
<?php

$name = "Baljinder";
$age = 20;
$marks = 85.5;
$is_student = true;
$subjects = array("PHP", "HTML", "CSS");

echo $name;
echo "<br>";

echo $age;
echo "<br>";

echo $marks;
echo "<br>";

var_dump($is_student);

?>
```

---

## 6. PHP Variable Scope

Variable scope refers to the area of a program where a variable can be accessed.

PHP has four main types of variable scope.

### A. Local Variable

A local variable is declared inside a function and can be accessed only within that function.

**Example:**

```php
<?php

function student() {

    $name = "Baljinder";

    echo $name;
}

student();

?>
```

### B. Global Variable

A global variable is declared outside a function. To access it inside a function, the `global` keyword can be used.

**Example:**

```php
<?php

$name = "Baljinder";

function display() {

    global $name;

    echo $name;
}

display();

?>
```

### C. Static Variable

A static variable retains its value between function calls.

**Example:**

```php
<?php

function counter() {

    static $count = 0;

    $count++;

    echo $count . "<br>";
}

counter();
counter();
counter();

?>
```

**Output:**

```text
1
2
3
```

### D. Parameter Variable

A parameter variable receives a value when a function is called.

**Example:**

```php
<?php

function display($name) {

    echo "Welcome " . $name;
}

display("Baljinder");

?>
```

---

## 7. How to Run PHP Code

PHP is a server-side scripting language, so it requires a PHP-enabled server to execute PHP programs.

For beginners, XAMPP is commonly used to run PHP programs on a local computer.

### Requirements

1. XAMPP Server.
2. Code Editor (VS Code or Notepad++).
3. Web Browser (Chrome, Firefox, etc.).

### Steps to Run PHP Code Using XAMPP

**Step 1: Install XAMPP**

Download and install XAMPP on your computer.

Website: https://www.apachefriends.org/

**Step 2: Open XAMPP Control Panel**

After installation, open the XAMPP Control Panel.

**Step 3: Start Apache**

Click the Start button next to Apache.

Apache acts as the local web server that executes PHP files.

**Step 4: Create a PHP File**

Open the XAMPP installation folder and go to:

```text
C:\xampp\htdocs
```

Create a new folder named:

```text
php_practice
```

Inside this folder, create a file named:

```text
index.php
```

**Step 5: Write PHP Code**

Add the following code to `index.php`:

```php
<!DOCTYPE html>
<html>
<head>
    <title>My First PHP Program</title>
</head>
<body>

<h1>PHP Programming</h1>

<?php

echo "Hello World!";

echo "<br>";

echo "My First PHP Program";

?>

</body>
</html>
```

**Step 6: Run the PHP File**

Open your web browser and enter:

```text
http://localhost/php_practice/
```

**Output:**

```text
PHP Programming

Hello World!
My First PHP Program
```

### PHP Folder Structure

```text
C:
 └── xampp
      └── htdocs
           └── php_practice
                └── index.php
```

### Important Points

- PHP files must be saved with the `.php` extension.
- Apache must be running in XAMPP.
- PHP files should be placed inside the `htdocs` folder or one of its subfolders.
- PHP code should be accessed through `localhost`.
- Do not open PHP files directly by double-clicking them in the browser.

---

## 8. PHP Echo and Print Statements

PHP provides two commonly used language constructs to display output: `echo` and `print`.

### A. Echo Statement

The `echo` statement is used to display one or more strings.

**Example:**

```php
<?php

echo "Welcome to PHP";

echo "<br>";

echo "Learning PHP Programming";

?>
```

### B. Print Statement

The `print` statement is also used to display output. It returns the value `1`.

**Example:**

```php
<?php

print "Hello World!";

?>
```

### Difference Between Echo and Print

| Echo | Print |
|---|---|
| Can output multiple arguments. | Accepts one argument. |
| Does not return a value. | Returns 1. |
| Commonly used to display output. | Also used to display output. |

---
# Day 6 – CSS and PHP

# Part 1: CSS

## 1. CSS Display Property

The CSS `display` property is used to control how an HTML element appears on a webpage. It defines how an element is displayed and how it occupies space.

### Syntax

```css
selector {
    display: value;
}
```

### Common Display Values

| Display Value | Description |
|---|---|
| `block` | Starts on a new line and takes full available width. |
| `inline` | Does not start on a new line and takes only required width. |
| `inline-block` | Behaves like inline but allows width and height. |
| `none` | Hides the element completely. |
| `flex` | Creates a flexible layout. |
| `grid` | Creates a grid-based layout. |

### Example

```html
<!DOCTYPE html>
<html>
<head>
<style>
.block {
    display: block;
    background-color: lightblue;
}

.inline {
    display: inline;
    background-color: lightgreen;
}

.hidden {
    display: none;
}
</style>
</head>
<body>

<h2>Block Element</h2>
<div class="block">This is a block element.</div>

<h2>Inline Element</h2>
<span class="inline">This is inline.</span>
<span class="inline">Another inline element.</span>

<p class="hidden">This paragraph is hidden.</p>

</body>
</html>
```

## 2. Inline and Block-Level Elements

HTML elements are generally divided into two categories: block-level elements and inline elements.

### A. Block-Level Elements

A block-level element always starts on a new line and normally occupies the full available width of its parent container.

**Examples:**

- `<div>`
- `<p>`
- `<h1>` to `<h6>`
- `<section>`
- `<header>`
- `<footer>`
- `<ul>`
- `<li>`

```html
<div>This is a block element.</div>
<p>This is another block element.</p>
<h2>Welcome</h2>
```

### B. Inline Elements

Inline elements do not start on a new line. They occupy only the space required by their content.

**Examples:**

- `<span>`
- `<a>`
- `<strong>`
- `<b>`
- `<i>`
- `<em>`
- `<label>`

```html
<p>
    This is <strong>important</strong> text.
    Visit <a href="https://www.google.com">Google</a>.
</p>
```

### Difference Between Inline and Block Elements

| Block-Level Elements | Inline Elements |
|---|---|
| Start on a new line. | Do not start on a new line. |
| Usually take full available width. | Take only required width. |
| Width and height can be set. | Width and height generally do not apply normally. |
| Examples: `div`, `p`, `h1`. | Examples: `span`, `a`, `b`. |

## 3. CSS Pseudo-Classes

A pseudo-class is used to define the special state of an HTML element.

It is written using a single colon (`:`).

### Syntax

```css
selector:pseudo-class {
    property: value;
}
```

### Common Pseudo-Classes

| Pseudo-Class | Description |
|---|---|
| `:hover` | Applies style when the mouse moves over an element. |
| `:active` | Applies style when an element is being clicked. |
| `:focus` | Applies style when an input receives focus. |
| `:visited` | Selects a visited link. |
| `:first-child` | Selects the first child element. |
| `:last-child` | Selects the last child element. |
| `:nth-child()` | Selects a child based on its position. |

### Example

```html
<!DOCTYPE html>
<html>
<head>
<style>
button:hover {
    background-color: green;
    color: white;
}

input:focus {
    background-color: lightyellow;
}

p:first-child {
    color: red;
}

a:visited {
    color: purple;
}
</style>
</head>
<body>

<button>Move Mouse Here</button>

<br><br>

<input type="text" placeholder="Enter your name">

<div>
    <p>First paragraph</p>
    <p>Second paragraph</p>
</div>

<a href="https://www.google.com">Visit Google</a>

</body>
</html>
```

## 4. CSS Pseudo-Elements

A pseudo-element is used to style a specific part of an HTML element or insert content before or after an element.

It is generally written using double colons (`::`).

### Syntax

```css
selector::pseudo-element {
    property: value;
}
```

### Common Pseudo-Elements

| Pseudo-Element | Description |
|---|---|
| `::before` | Adds content before an element's content. |
| `::after` | Adds content after an element's content. |
| `::first-letter` | Styles the first letter. |
| `::first-line` | Styles the first line. |
| `::selection` | Styles selected text. |
| `::placeholder` | Styles placeholder text in an input. |

### Example

```html
<!DOCTYPE html>
<html>
<head>
<style>
h2::before {
    content: "★ ";
    color: orange;
}

h2::after {
    content: " ★";
    color: orange;
}

p::first-letter {
    color: red;
    font-size: 30px;
}

input::placeholder {
    color: blue;
}
</style>
</head>
<body>

<h2>Welcome to CSS</h2>

<p>This is an example of a pseudo-element.</p>

<input type="text" placeholder="Enter your name">

</body>
</html>
```

### Difference Between Pseudo-Class and Pseudo-Element

| Pseudo-Class | Pseudo-Element |
|---|---|
| Selects an element in a particular state. | Styles a specific part of an element. |
| Uses a single colon (`:`). | Generally uses double colons (`::`). |
| Example: `:hover` | Example: `::before` |
| Example: `:focus` | Example: `::first-letter` |

---

# Part 2: PHP

## 5. Types of Variables in PHP

PHP variables are used to store data. Based on their scope, PHP variables are mainly divided into three types:

1. Local Variables
2. Global Variables
3. Static Variables

### A. Local Variables

A local variable is declared inside a function and can only be accessed within that function.

**Example:**

```php
<?php

function display() {
    $name = "Baljinder";
    echo $name;
}

display();

?>
```

**Output:**

```text
Baljinder
```

### B. Global Variables

A global variable is declared outside a function. To access it inside a function, we can use the `global` keyword or the `$GLOBALS` array.

**Example:**

```php
<?php

$name = "Baljinder";

function display() {
    global $name;
    echo $name;
}

display();

?>
```

**Output:**

```text
Baljinder
```

### C. Static Variables

A static variable is declared inside a function using the `static` keyword. Its value is preserved between function calls.

**Example:**

```php
<?php

function counter() {
    static $count = 0;

    $count++;

    echo $count . "<br>";
}

counter();
counter();
counter();

?>
```

**Output:**

```text
1
2
3
```

### Difference Between Three Types of Variables

| Local Variable | Global Variable | Static Variable |
|---|---|---|
| Declared inside a function. | Declared outside a function. | Declared inside a function using `static`. |
| Accessible only inside its function. | Can be accessed inside a function using `global` or `$GLOBALS`. | Accessible only inside its function. |
| Normally exists during function execution. | Exists outside the function in its global scope. | Retains its value between function calls. |
# Day 8 – CSS and PHP

# Part 1: CSS3 – Grid Layout

## 1. Introduction to CSS Grid

CSS Grid is a two-dimensional layout system used to create web page layouts using rows and columns.

It allows developers to arrange elements horizontally and vertically at the same time.

CSS Grid is useful for creating responsive websites, image galleries, dashboards, and page layouts.

### Features of CSS Grid

- Creates layouts using rows and columns.
- Controls horizontal and vertical alignment.
- Provides spacing between rows and columns.
- Makes responsive web design easier.
- Allows elements to occupy multiple rows or columns.

## 2. Basic Syntax of CSS Grid

To create a grid layout, we use `display: grid`.

```css
.container {
    display: grid;
}
```

The parent element becomes a grid container, and its direct children become grid items.

## 3. Important CSS Grid Properties

| Property | Description |
|---|---|
| `display: grid` | Creates a grid container. |
| `grid-template-columns` | Defines the number and size of columns. |
| `grid-template-rows` | Defines the number and size of rows. |
| `gap` | Adds space between rows and columns. |
| `row-gap` | Adds space between rows. |
| `column-gap` | Adds space between columns. |
| `justify-items` | Aligns grid items horizontally inside their cells. |
| `align-items` | Aligns grid items vertically inside their cells. |
| `grid-column` | Controls how many columns an item occupies or where it is placed. |
| `grid-row` | Controls how many rows an item occupies or where it is placed. |

## 4. Grid Template Columns

The `grid-template-columns` property defines the number and width of columns.

### Example

```html
<!DOCTYPE html>
<html>
<head>
<style>
.container {
    display: grid;
    grid-template-columns: 200px 200px 200px;
    gap: 10px;
}

.box {
    background-color: lightblue;
    padding: 30px;
    text-align: center;
}
</style>
</head>
<body>

<div class="container">
    <div class="box">Box 1</div>
    <div class="box">Box 2</div>
    <div class="box">Box 3</div>
    <div class="box">Box 4</div>
    <div class="box">Box 5</div>
    <div class="box">Box 6</div>
</div>

</body>
</html>
```

In this example, the grid contains three columns, each with a width of 200px.

## 5. Grid Template Rows

The `grid-template-rows` property defines the height of grid rows.

```css
.container {
    display: grid;
    grid-template-columns: 150px 150px;
    grid-template-rows: 100px 100px;
    gap: 10px;
}
```

## 6. CSS Grid Gap

The `gap` property adds space between grid rows and columns.

```css
.container {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;
    gap: 20px;
}
```

We can also use:

```css
.container {
    row-gap: 15px;
    column-gap: 20px;
}
```

## 7. Fraction Unit (fr)

The `fr` unit represents a fraction of the available space in a grid container.

### Example

```css
.container {
    display: grid;
    grid-template-columns: 1fr 2fr 1fr;
}
```

In this example:

- First column gets one fraction.
- Second column gets two fractions.
- Third column gets one fraction.

The available space is divided into four equal fractions.

## 8. Grid Column and Grid Row

These properties are used to control how much space an item occupies in a grid.

### Example

```html
<!DOCTYPE html>
<html>
<head>
<style>
.container {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;
    gap: 10px;
}

.box {
    background-color: lightgreen;
    padding: 20px;
    text-align: center;
}

.box1 {
    grid-column: span 2;
}

.box4 {
    grid-row: span 2;
}
</style>
</head>
<body>

<div class="container">
    <div class="box box1">Box 1</div>
    <div class="box">Box 2</div>
    <div class="box">Box 3</div>
    <div class="box box4">Box 4</div>
    <div class="box">Box 5</div>
    <div class="box">Box 6</div>
</div>

</body>
</html>
```

## 9. Responsive CSS Grid

CSS Grid can be used to create responsive layouts that automatically adjust according to screen size.

### Example

```html
<!DOCTYPE html>
<html>
<head>
<style>
.container {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 15px;
}

.box {
    background-color: lightblue;
    padding: 30px;
    text-align: center;
}
</style>
</head>
<body>

<div class="container">
    <div class="box">Box 1</div>
    <div class="box">Box 2</div>
    <div class="box">Box 3</div>
    <div class="box">Box 4</div>
</div>

</body>
</html>
```

**Explanation:**

- `repeat()` repeats the column pattern.
- `auto-fit` fits as many columns as possible.
- `minmax(200px, 1fr)` sets a minimum width of 200px and allows columns to grow.

## 10. Difference Between Flexbox and Grid

| Flexbox | Grid |
|---|---|
| It is a one-dimensional layout system. | It is a two-dimensional layout system. |
| Arranges items in a row or column. | Arranges items in rows and columns. |
| Mainly controls one axis at a time. | Controls both axes together. |
| Useful for navigation bars and small components. | Useful for complete page layouts and dashboards. |

---

# Part 2: PHP

## 11. Introduction to $_FILES in PHP

`$_FILES` is a PHP superglobal variable used to handle files uploaded through an HTML form.

It allows PHP to access information about uploaded files, such as:

- File name
- File type
- Temporary file location
- File size
- Upload error

### Important Requirements for File Upload

1. The form must use `method="POST"`.
2. The form must include `enctype="multipart/form-data"`.
3. The file input must have a `name` attribute.
4. The PHP file must use the `$_FILES` variable to access the uploaded file.

## 12. Syntax of $_FILES

```php
$_FILES['file_name']['property'];
```

### Important Properties of $_FILES

| Property | Description |
|---|---|
| `name` | Original name of the uploaded file. |
| `type` | Browser-provided MIME type of the file. |
| `tmp_name` | Temporary location of the uploaded file on the server. |
| `size` | Size of the uploaded file in bytes. |
| `error` | Upload error code. |

## 13. HTML Form for File Upload

```html
<!DOCTYPE html>
<html>
<body>

<h2>Upload Your File</h2>

<form action="upload.php" method="POST"
      enctype="multipart/form-data">

    Select File:
    <input type="file" name="myfile" required>

    <br><br>

    <button type="submit">Upload File</button>

</form>

</body>
</html>
```

## 14. PHP Code to Upload a File

Create a PHP file named `upload.php`.

```php
<?php

if ($_SERVER["REQUEST_METHOD"] == "POST") {

    if (isset($_FILES['myfile']) &&
        $_FILES['myfile']['error'] === UPLOAD_ERR_OK) {

        $filename = basename($_FILES['myfile']['name']);

        $tempname = $_FILES['myfile']['tmp_name'];

        $folder = "uploads/" . $filename;

        if (move_uploaded_file($tempname, $folder)) {

            echo "File uploaded successfully!";

        } else {

            echo "File upload failed.";

        }

    } else {

        echo "Please select a file or check the upload error.";

    }

}

?>
```

### Explanation

- `$_FILES['myfile']['name']` gets the original file name.
- `$_FILES['myfile']['tmp_name']` gets the temporary file location.
- `basename()` extracts the file name.
- `move_uploaded_file()` moves the uploaded file to the destination folder.
- `UPLOAD_ERR_OK` checks whether the upload completed successfully.

**Important:** Create an `uploads` folder in the same project directory before running this example.

## 15. File Upload with File Type and Size Validation

For security, uploaded files should be validated before saving them.

```php
<?php

if ($_SERVER["REQUEST_METHOD"] == "POST") {

    if (isset($_FILES['myfile']) &&
        $_FILES['myfile']['error'] === UPLOAD_ERR_OK) {

        $tmpname = $_FILES['myfile']['tmp_name'];
        $filename = basename($_FILES['myfile']['name']);

        // Maximum file size: 2 MB
        $maxSize = 2 * 1024 * 1024;

        // Check file size
        if ($_FILES['myfile']['size'] > $maxSize) {
            die("File size must be less than 2 MB.");
        }

        // Check actual MIME type
        $finfo = new finfo(FILEINFO_MIME_TYPE);
        $mime = $finfo->file($tmpname);

        $allowedTypes = [
            'image/jpeg' => 'jpg',
            'image/png' => 'png',
            'application/pdf' => 'pdf'
        ];

        if (!isset($allowedTypes[$mime])) {
            die("Invalid file type.");
        }

        // Generate a unique file name
        $newName = bin2hex(random_bytes(16)) . "." . $allowedTypes[$mime];

        $folder = "uploads/" . $newName;

        if (move_uploaded_file($tmpname, $folder)) {
            echo "File uploaded successfully!";
        } else {
            echo "Upload failed.";
        }

    } else {
        echo "Please select a valid file.";
    }

}

?>
```

This example allows JPEG, PNG, and PDF files up to 2 MB. The `uploads` directory should also be configured so that uploaded files cannot execute as server-side scripts.

---

## 16. Introduction to the `<pre>` Tag in HTML

The `<pre>` tag stands for Preformatted Text.

It is used to display text exactly as it is written in the HTML document, including spaces, tabs, and line breaks.

Normally, HTML ignores extra spaces and line breaks. However, the `<pre>` tag preserves them.

### Syntax

```html
<pre>
    Text written here
    is displayed with
    its original spacing.
</pre>
```

### Example

```html
<!DOCTYPE html>
<html>
<body>

<h2>Normal Paragraph</h2>

<p>
Hello
    Welcome
        to HTML
</p>

<h2>Preformatted Text</h2>

<pre>
Hello
    Welcome
        to HTML
</pre>

</body>
</html>
```

### Output Difference

**Normal Paragraph:**

Extra spaces and line breaks are generally collapsed into normal spacing.

**Preformatted Text:**

The original spaces and line breaks are preserved.

## 17. Uses of the `<pre>` Tag

- Displaying programming code.
- Showing text with specific spacing.
- Displaying ASCII art.
- Preserving line breaks and indentation.
- Showing formatted text.

### Example: Displaying PHP Code Using `<pre>`

```html
<!DOCTYPE html>
<html>
<body>

<h2>PHP Code Example</h2>

<pre>
<?php
$name = "Baljinder";
echo "Hello " . $name;
?>
</pre>

</body>
</html>
```

**Note:** The `<pre>` tag preserves whitespace, but it does not automatically escape HTML characters. To display code safely, use `htmlspecialchars()`.

### Example: Displaying PHP Code Safely

```php
<?php

$code = '<?php
$name = "Baljinder";
echo "Hello " . $name;
?>';

echo "<pre>";
echo htmlspecialchars($code);
echo "</pre>";

?>
```

## 18. Difference Between `<p>` and `<pre>` Tags

| `<p>` Tag | `<pre>` Tag |
|---|---|
| Used to create a paragraph. | Used to display preformatted text. |
| Extra spaces are generally ignored. | Spaces are preserved. |
| Line breaks are controlled by browser layout. | Original line breaks are preserved. |
| Commonly used for normal text. | Commonly used for code and formatted text. |

---
# Day 9 – CSS and PHP

# Part 1: CSS – Grid Properties

## 1. Introduction to CSS Grid Properties

CSS Grid is a two-dimensional layout system used to arrange HTML elements in rows and columns.

Grid properties help control the size, position, alignment, and spacing of grid items.

CSS Grid properties are divided into two categories:

1. Grid Container Properties
2. Grid Item Properties

## 2. Grid Container Properties

Grid container properties are applied to the parent element that contains all grid items.

### A. `display: grid`

This property converts an HTML element into a grid container.

```css
.container {
    display: grid;
}
```

### B. `grid-template-columns`

This property defines the number and width of columns in a grid.

```css
.container {
    display: grid;
    grid-template-columns: 100px 200px 100px;
}
```

**Output:** Creates three columns with widths of 100px, 200px, and 100px.

### C. `grid-template-rows`

This property defines the height of grid rows.

```css
.container {
    display: grid;
    grid-template-rows: 100px 150px 100px;
}
```

### D. `grid-template-areas`

This property defines a layout using named grid areas.

```css
.container {
    display: grid;
    grid-template-columns: 1fr 2fr;
    grid-template-areas:
        "header header"
        "sidebar main"
        "footer footer";
    gap: 10px;
}

.header {
    grid-area: header;
}

.sidebar {
    grid-area: sidebar;
}

.main {
    grid-area: main;
}

.footer {
    grid-area: footer;
}
```

### E. `gap`

The `gap` property adds space between grid rows and columns.

```css
.container {
    display: grid;
    gap: 20px;
}
```

We can also use:

```css
.container {
    row-gap: 10px;
    column-gap: 20px;
}
```

### F. `justify-items`

This property aligns grid items horizontally inside their grid cells.

```css
.container {
    display: grid;
    justify-items: center;
}
```

Common values:

- `start`
- `end`
- `center`
- `stretch`

### G. `align-items`

This property aligns grid items vertically inside their grid cells.

```css
.container {
    display: grid;
    align-items: center;
}
```

Common values:

- `start`
- `end`
- `center`
- `stretch`

### H. `place-items`

This is a shorthand property for `align-items` and `justify-items`.

```css
.container {
    display: grid;
    place-items: center;
}
```

### I. `justify-content`

This property aligns the entire grid along the horizontal axis when extra space is available.

```css
.container {
    display: grid;
    justify-content: center;
}
```

### J. `align-content`

This property aligns the entire grid along the vertical axis when extra space is available.

```css
.container {
    display: grid;
    align-content: center;
}
```

## 3. Grid Item Properties

Grid item properties are applied to individual child elements inside a grid container.

### A. `grid-column`

This property controls the column position or the number of columns an item occupies.

```css
.item1 {
    grid-column: span 2;
}
```

### B. `grid-row`

This property controls the row position or the number of rows an item occupies.

```css
.item2 {
    grid-row: span 2;
}
```

### C. `grid-area`

This property assigns an item to a named grid area or defines its position using grid lines.

```css
.header {
    grid-area: header;
}
```

### D. `justify-self`

This property aligns an individual grid item horizontally inside its cell.

```css
.item1 {
    justify-self: center;
}
```

### E. `align-self`

This property aligns an individual grid item vertically inside its cell.

```css
.item1 {
    align-self: center;
}
```

### F. `place-self`

This is a shorthand property for `align-self` and `justify-self`.

```css
.item1 {
    place-self: center;
}
```

## 4. Other Useful Grid Functions and Values

| Property / Value | Description |
|---|---|
| `fr` | Divides available space into fractions. |
| `repeat()` | Repeats a column or row pattern. |
| `minmax()` | Defines minimum and maximum track sizes. |
| `auto-fit` | Fits as many tracks as possible into the available space. |
| `auto-fill` | Creates as many tracks as possible, keeping empty tracks when space allows. |
| `min-content` | Uses the minimum size required by the content. |
| `max-content` | Uses the maximum size required by the content. |

### Example of Repeat and Minmax

```css
.container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 15px;
}
```

### Responsive Grid Example

```css
.container {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 15px;
}
```

## 5. Complete Example of CSS Grid

```html
<!DOCTYPE html>
<html>
<head>
<style>
.container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    grid-template-rows: 100px 100px;
    gap: 15px;
    padding: 10px;
}

.item {
    background-color: steelblue;
    color: white;
    padding: 20px;
    text-align: center;
}

.item1 {
    grid-column: span 2;
}

.item4 {
    grid-row: span 2;
}
</style>
</head>
<body>

<h2>CSS Grid Properties</h2>

<div class="container">
    <div class="item item1">Item 1</div>
    <div class="item">Item 2</div>
    <div class="item">Item 3</div>
    <div class="item item4">Item 4</div>
    <div class="item">Item 5</div>
    <div class="item">Item 6</div>
</div>

</body>
</html>
```

## 6. Difference Between Grid Container and Grid Item Properties

| Grid Container Properties | Grid Item Properties |
|---|---|
| Applied to the parent element. | Applied to individual child elements. |
| Control the overall grid layout. | Control the position and alignment of individual items. |
| Examples: `display`, `grid-template-columns`, `gap`. | Examples: `grid-column`, `grid-row`, `justify-self`. |

---

# Part 2: PHP – String Properties and Functions

## 7. Introduction to Strings in PHP

A string is a data type used to store a sequence of characters, such as letters, numbers, symbols, and spaces.

In PHP, strings can be written using single quotes or double quotes.

### Example

```php
<?php

$name = "Baljinder";
$city = 'Ludhiana';

echo $name;
echo "<br>";
echo $city;

?>
```

**Output:**

```text
Baljinder
Ludhiana
```

## 8. String Functions in PHP

PHP provides built-in string functions to perform different operations on strings, such as finding length, changing case, replacing text, and joining strings.

### A. `strlen()`

The `strlen()` function returns the length of a string, including spaces.

**Syntax:**

```php
strlen(string);
```

**Example:**

```php
<?php

$name = "Baljinder";

echo strlen($name);

?>
```

**Output:**

```text
9
```

### B. `str_word_count()`

This function counts the number of words in a string.

**Example:**

```php
<?php

$text = "Welcome to PHP programming";

echo str_word_count($text);

?>
```

**Output:**

```text
4
```

### C. `strtoupper()`

This function converts all lowercase letters into uppercase letters.

**Example:**

```php
<?php

$name = "baljinder";

echo strtoupper($name);

?>
```

**Output:**

```text
BALJINDER
```

### D. `strtolower()`

This function converts all uppercase letters into lowercase letters.

**Example:**

```php
<?php

$name = "BALJINDER";

echo strtolower($name);

?>
```

**Output:**

```text
baljinder
```

### E. `ucfirst()`

This function converts the first character of a string into uppercase.

**Example:**

```php
<?php

$name = "baljinder kaur";

echo ucfirst($name);

?>
```

**Output:**

```text
Baljinder kaur
```

### F. `ucwords()`

This function converts the first character of each word into uppercase.

**Example:**

```php
<?php

$name = "welcome to php";

echo ucwords($name);

?>
```

**Output:**

```text
Welcome To Php
```

### G. `strrev()`

This function reverses a string.

**Example:**

```php
<?php

$text = "Hello";

echo strrev($text);

?>
```

**Output:**

```text
olleH
```

### H. `strpos()`

This function finds the position of the first occurrence of a word or character in a string.

Positions start from 0.

**Example:**

```php
<?php

$text = "Hello World";

echo strpos($text, "World");

?>
```

**Output:**

```text
6
```

### I. `str_replace()`

This function replaces a particular word or character with another value.

**Syntax:**

```php
str_replace(search, replace, string);
```

**Example:**

```php
<?php

$text = "Hello World";

echo str_replace("World", "PHP", $text);

?>
```

**Output:**

```text
Hello PHP
```

### J. `substr()`

This function returns a part of a string.

**Syntax:**

```php
substr(string, start, length);
```

**Example:**

```php
<?php

$text = "Hello World";

echo substr($text, 0, 5);

?>
```

**Output:**

```text
Hello
```

### K. `trim()`

This function removes whitespace from the beginning and end of a string.

**Example:**

```php
<?php

$name = "  Baljinder  ";

echo trim($name);

?>
```

**Output:**

```text
Baljinder
```

### L. `strcmp()`

This function compares two strings. It returns 0 when both strings are equal, a negative number when the first string is smaller, and a positive number when the first string is greater according to binary comparison.

**Example:**

```php
<?php

$a = "Hello";
$b = "Hello";

echo strcmp($a, $b);

?>
```

**Output:**

```text
0
```

### M. `str_repeat()`

This function repeats a string a specified number of times.

**Example:**

```php
<?php

echo str_repeat("PHP ", 3);

?>
```

**Output:**

```text
PHP PHP PHP
```

### N. `explode()`

This function converts a string into an array using a separator.

**Example:**

```php
<?php

$text = "HTML,CSS,PHP";

$result = explode(",", $text);

print_r($result);

?>
```

**Output:**

```text
Array
(
    [0] => HTML
    [1] => CSS
    [2] => PHP
)
```

### O. `implode()`

This function joins array elements into a single string using a separator.

**Example:**

```php
<?php

$subjects = ["HTML", "CSS", "PHP"];

echo implode(", ", $subjects);

?>
```

**Output:**

```text
HTML, CSS, PHP
```

## 9. Important PHP String Functions – Quick Revision

| Function | Use |
|---|---|
| `strlen()` | Finds string length. |
| `str_word_count()` | Counts words. |
| `strtoupper()` | Converts text to uppercase. |
| `strtolower()` | Converts text to lowercase. |
| `ucfirst()` | Capitalizes the first character. |
| `ucwords()` | Capitalizes the first character of each word. |
| `strrev()` | Reverses a string. |
| `strpos()` | Finds the position of text. |
| `str_replace()` | Replaces text. |
| `substr()` | Extracts part of a string. |
| `trim()` | Removes whitespace from both ends. |
| `strcmp()` | Compares two strings. |
| `str_repeat()` | Repeats a string. |
| `explode()` | Converts a string into an array. |
| `implode()` | Converts an array into a string. |

## 10. Practical Example – PHP String Functions

```php
<?php

$name = "baljinder kaur";

echo "Original String: " . $name . "<br>";

echo "Length: " . strlen($name) . "<br>";

echo "Uppercase: " . strtoupper($name) . "<br>";

echo "Lowercase: " . strtolower($name) . "<br>";

echo "Reverse: " . strrev($name) . "<br>";

echo "Word Count: " . str_word_count($name) . "<br>";

echo "First Character: " . ucfirst($name) . "<br>";

echo "Capitalized Words: " . ucwords($name) . "<br>";

echo "Replace: " . str_replace("kaur", "K.", $name);

?>
```
# Web Development Training – Day 10 to Day 15

**Technologies Covered:** Bootstrap, PHP, MySQL, JavaScript, HTML and CSS

---

# DAY 10 – Bootstrap and PHP with MySQL

## 1. Bootstrap

Bootstrap is a free, open-source CSS framework used to create responsive and mobile-friendly websites quickly.

### Features of Bootstrap
- Responsive web design.
- Predefined CSS classes.
- Grid system.
- Ready-made buttons, forms, tables and navigation bars.
- Supports mobile, tablet and desktop screens.
- Reduces the amount of CSS code.

### Adding Bootstrap to HTML

```html
<!DOCTYPE html>
<html>
<head>
    <title>Bootstrap Example</title>

    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css"
    rel="stylesheet">
</head>
<body>

    <div class="container mt-5">
        <h1 class="text-primary">Welcome to Bootstrap</h1>

        <button class="btn btn-success">
            Click Me
        </button>
    </div>

    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>

</body>
</html>
```

## 2. Bootstrap Classes

Bootstrap uses predefined classes to style HTML elements.

| Class | Purpose |
|---|---|
| `container` | Creates a responsive container |
| `container-fluid` | Full-width container |
| `row` | Creates a horizontal row |
| `col` | Creates a column |
| `text-center` | Centers text |
| `text-primary` | Blue text |
| `text-danger` | Red text |
| `bg-success` | Green background |
| `mt-3` | Margin top |
| `mb-3` | Margin bottom |
| `p-3` | Padding |
| `btn` | Basic button |
| `btn-primary` | Blue button |
| `rounded` | Rounded corners |
| `shadow` | Adds shadow |

### Bootstrap Grid System

Bootstrap uses a 12-column grid system.

```html
<div class="container">
    <div class="row">

        <div class="col-md-6 bg-primary text-white">
            First Column
        </div>

        <div class="col-md-6 bg-success text-white">
            Second Column
        </div>

    </div>
</div>
```

### Responsive Classes

| Class | Screen Size |
|---|---|
| `col-sm-6` | Small screens |
| `col-md-6` | Medium screens |
| `col-lg-6` | Large screens |
| `col-xl-6` | Extra-large screens |
| `col-12` | Full width |

## 3. DBMS (Database Management System)

DBMS stands for Database Management System.

It is software used to store, manage, organize and retrieve data from a database.

**Examples:**
- MySQL
- Oracle
- Microsoft SQL Server
- PostgreSQL
- SQLite

### Advantages of DBMS
1. Stores data systematically.
2. Reduces data duplication.
3. Provides data security.
4. Allows easy data retrieval.
5. Supports backup and recovery.

## 4. RDBMS (Relational Database Management System)

RDBMS is a type of DBMS that stores data in tables consisting of rows and columns.

Tables can be connected through relationships.

**Examples:** MySQL, Oracle, PostgreSQL and SQL Server.

### Difference Between DBMS and RDBMS

| DBMS | RDBMS |
|---|---|
| Manages databases | Manages relational databases |
| May use different storage structures | Uses tables |
| Relationships are not essential | Supports relationships |
| Examples include file-based systems | Examples include MySQL and Oracle |

## 5. MySQL

MySQL is an open-source relational database management system used to store and manage website data.

### What is a Query?

A query is an instruction given to a database to perform an operation.

Example:

```sql
SELECT * FROM students;
```

## 6. MySQL Commands

### Create Database

```sql
CREATE DATABASE college;
```

### Select Database

```sql
USE college;
```

### Create Table

```sql
CREATE TABLE students (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(100),
    age INT
);
```

### Insert Data

```sql
INSERT INTO students (name, email, age)
VALUES ('Baljinder', 'baljinder@gmail.com', 20);
```

### Display Data

```sql
SELECT * FROM students;
```

### Update Data

```sql
UPDATE students
SET name = 'Simran'
WHERE id = 1;
```

### Delete Data

```sql
DELETE FROM students
WHERE id = 1;
```

## 7. CRUD Operations

CRUD represents four basic database operations.

| Operation | Meaning | SQL Command |
|---|---|---|
| C | Create | INSERT |
| R | Read | SELECT |
| U | Update | UPDATE |
| D | Delete | DELETE |

## 8. Comments in MySQL

Comments are used to explain code. They are ignored during execution.

```sql
-- Single-line comment

# Another single-line comment

/*
Multiple-line
comment
*/
```

## 9. Connecting PHP with MySQL

PHP can connect to MySQL using MySQLi or PDO.

### Database Connection – db.php

```php
<?php

$servername = "localhost";
$username = "root";
$password = "";
$database = "college";

$conn = mysqli_connect(
    $servername,
    $username,
    $password,
    $database
);

if (!$conn) {
    die("Connection failed: " . mysqli_connect_error());
}

echo "Database Connected Successfully";

?>
```

### Display Data Using PHP

```php
<?php

include 'db.php';

$sql = "SELECT * FROM students";

$result = mysqli_query($conn, $sql);

while ($row = mysqli_fetch_assoc($result)) {

    echo "ID: " . $row['id'] . "<br>";
    echo "Name: " . $row['name'] . "<br>";
    echo "Email: " . $row['email'] . "<br>";

}

?>
```

### PHP Insert Data into MySQL

```php
<?php

include 'db.php';

if (isset($_POST['submit'])) {

    $name = $_POST['name'];
    $email = $_POST['email'];
    $age = $_POST['age'];

    $sql = "INSERT INTO students (name, email, age)
            VALUES (?, ?, ?)";

    $stmt = mysqli_prepare($conn, $sql);

    mysqli_stmt_bind_param($stmt, "ssi", $name, $email, $age);

    if (mysqli_stmt_execute($stmt)) {
        echo "Data Inserted Successfully";
    } else {
        echo "Error Inserting Data";
    }
}

?>

<form method="POST">

    <input type="text" name="name" placeholder="Enter Name" required>

    <input type="email" name="email" placeholder="Enter Email" required>

    <input type="number" name="age" placeholder="Enter Age" required>

    <button type="submit" name="submit">Submit</button>

</form>
```

**Important:** `db.php` connects the website with the database. Other PHP files can include this file using `include`.

---

# DAY 11 – Upload Multiple Images Using PHP

## 1. File Uploading in PHP

PHP provides the `$_FILES` superglobal variable to upload files from an HTML form to the server.

### Important Requirements

- Form method must be POST.
- Form must use `enctype="multipart/form-data"`.
- Input type must be file.
- PHP uses `$_FILES` to access uploaded files.

## 2. Upload Single Image

### HTML Form

```html
<form action="upload.php" method="POST"
enctype="multipart/form-data">

    <input type="file" name="image" accept="image/*">

    <button type="submit" name="submit">
        Upload Image
    </button>

</form>
```

### upload.php

```php
<?php

if (isset($_POST['submit'])) {

    $filename = $_FILES['image']['name'];
    $tempname = $_FILES['image']['tmp_name'];

    $folder = "uploads/" . basename($filename);

    if (move_uploaded_file($tempname, $folder)) {
        echo "Image Uploaded Successfully";
    } else {
        echo "Image Upload Failed";
    }
}

?>
```

## 3. Upload Multiple Images

### HTML Code

```html
<!DOCTYPE html>
<html>
<head>
    <title>Multiple Image Upload</title>
</head>
<body>

    <form action="multiple_upload.php"
    method="POST"
    enctype="multipart/form-data">

        <input type="file"
        name="images[]"
        accept="image/*"
        multiple
        required>

        <button type="submit" name="upload">
            Upload Images
        </button>

    </form>

</body>
</html>
```

### PHP Code – multiple_upload.php

```php
<?php

if (isset($_POST['upload'])) {

    $total = count($_FILES['images']['name']);

    for ($i = 0; $i < $total; $i++) {

        $filename = $_FILES['images']['name'][$i];

        $tempname = $_FILES['images']['tmp_name'][$i];

        $error = $_FILES['images']['error'][$i];

        $extension = strtolower(pathinfo($filename, PATHINFO_EXTENSION));

        $allowed = ['jpg', 'jpeg', 'png', 'gif', 'webp'];

        if ($error === UPLOAD_ERR_OK &&
            in_array($extension, $allowed)) {

            $newname = uniqid('image_', true) . '.' . $extension;

            $folder = "uploads/" . $newname;

            if (move_uploaded_file($tempname, $folder)) {
                echo "Uploaded: " . htmlspecialchars($newname) . "<br>";
            }

        } else {
            echo "Invalid file or upload error<br>";
        }
    }
}

?>
```

**Note:** Create an `uploads` folder in your project directory. For a real website, also validate file size and MIME type using server-side checks.

## 4. Important PHP File Upload Properties

| Property | Meaning |
|---|---|
| `$_FILES['image']['name']` | Original file name |
| `$_FILES['image']['type']` | Browser-reported file type |
| `$_FILES['image']['tmp_name']` | Temporary file location |
| `$_FILES['image']['size']` | File size |
| `$_FILES['image']['error']` | Upload error code |

---

# DAY 12 – JavaScript Basics

## 1. Introduction to JavaScript

JavaScript is a scripting language used to make websites interactive and dynamic.

### Uses of JavaScript

1. Form validation.
2. Button click events.
3. Dynamic content.
4. Calculations.
5. Animations.
6. DOM manipulation.

## 2. JavaScript Output Methods

### console.log()

Displays output in the browser console.

```javascript
console.log("Hello JavaScript");
```

### document.write()

Displays output directly on the webpage.

```javascript
document.write("Welcome to JavaScript");
```

### alert()

Displays a popup message.

```javascript
alert("Hello User");
```

### innerHTML

Displays content inside an HTML element.

```html
<p id="demo"></p>

<script>
document.getElementById("demo").innerHTML =
"Hello World";
</script>
```

### print() Method

Opens the browser's print dialog.

```javascript
window.print();
```

## 3. Variables in JavaScript

Variables are containers used to store data.

JavaScript provides three main ways to declare variables.

### var

```javascript
var name = "Baljinder";
var age = 20;
```

### let

```javascript
let city = "Ludhiana";
let marks = 90;
```

### const

```javascript
const country = "India";
```

### Difference Between var, let and const

| var | let | const |
|---|---|---|
| Function scoped | Block scoped | Block scoped |
| Can be redeclared | Cannot be redeclared in same scope | Cannot be redeclared in same scope |
| Can be reassigned | Can be reassigned | Cannot be reassigned |
| Older declaration | Modern declaration | Used for fixed bindings |

## 4. Calling Variables

```javascript
let name = "Baljinder";

console.log(name);

document.write(name);

alert(name);
```

## 5. Constructing Variables

Variable names should follow these rules:

- Must begin with a letter, underscore or dollar sign.
- Cannot start with a number.
- Cannot contain spaces.
- JavaScript variable names are case-sensitive.
- Reserved keywords cannot be used as variable names.

```javascript
let firstName = "Baljinder";
let _age = 20;
let $price = 500;
```

## 6. Constants

Constants are declared using `const`.

```javascript
const PI = 3.14159;

console.log(PI);
```

A constant binding cannot be reassigned, but the contents of an object or array declared with `const` can still be modified.

## 7. JavaScript Data Types

JavaScript has different data types.

### Primitive Data Types

1. String
2. Number
3. Boolean
4. Undefined
5. Null
6. BigInt
7. Symbol

### Non-Primitive Data Type

1. Object
2. Array (a type of object)
3. Function (callable object)

Example:

```javascript
let name = "Baljinder";
let age = 20;
let marks = 85.5;
let isStudent = true;
let address;
let result = null;

console.log(typeof name);
console.log(typeof age);
console.log(typeof isStudent);
```

## 8. JavaScript Operators

### Arithmetic Operators

```javascript
let a = 10;
let b = 5;

console.log(a + b);
console.log(a - b);
console.log(a * b);
console.log(a / b);
console.log(a % b);
console.log(a ** b);
```

### Assignment Operators

```javascript
let x = 10;

x += 5;
x -= 2;
x *= 2;
x /= 2;

console.log(x);
```

### Comparison Operators

```javascript
let a = 10;
let b = 20;

console.log(a == b);
console.log(a === b);
console.log(a != b);
console.log(a !== b);
console.log(a > b);
console.log(a < b);
console.log(a >= b);
console.log(a <= b);
```

## 9. Functions in JavaScript

A function is a block of code designed to perform a particular task.

```javascript
function greet() {
    console.log("Hello User");
}

greet();
```

### Function with Parameters

```javascript
function addition(a, b) {
    return a + b;
}

let result = addition(10, 20);

console.log(result);
```

## 10. Arrays in JavaScript

An array stores multiple values in a single variable.

```javascript
let fruits = ["Apple", "Mango", "Banana"];

console.log(fruits[0]);
console.log(fruits[1]);
console.log(fruits[2]);
```

## 11. Objects in JavaScript

An object stores data in key-value pairs.

```javascript
let student = {
    name: "Baljinder",
    age: 20,
    course: "B.Tech CSE"
};

console.log(student.name);
console.log(student.age);
console.log(student.course);
```

## 12. JavaScript Input Methods

### Using prompt()

```javascript
let name = prompt("Enter your name");

alert("Welcome " + name);
```

### Using HTML Input

```html
<input type="text" id="username">

<button onclick="showName()">Submit</button>

<p id="result"></p>

<script>

function showName() {

    let name = document.getElementById("username").value;

    document.getElementById("result").innerHTML = name;

}

</script>
```

---

# DAY 13 – JavaScript Operators, Conditions, Loops and Strings

## 1. Logical Operators

Logical operators are used to combine multiple conditions.

| Operator | Meaning |
|---|---|
| `&&` | AND |
| `||` | OR |
| `!` | NOT |

### AND Operator

```javascript
let age = 20;

console.log(age >= 18 && age <= 30);
```

Both conditions must be true.

### OR Operator

```javascript
let marks = 85;

console.log(marks >= 90 || marks >= 80);
```

At least one condition must be true.

### NOT Operator

```javascript
let isStudent = true;

console.log(!isStudent);
```

## 2. Ternary Operator

The ternary operator is a short form of an if-else statement.

**Syntax:**

```javascript
condition ? expression1 : expression2;
```

Example:

```javascript
let age = 20;

let result = (age >= 18) ? "Eligible" : "Not Eligible";

console.log(result);
```

## 3. Conditional Statements

Conditional statements execute code depending on a condition.

### if Statement

```javascript
let age = 20;

if (age >= 18) {
    console.log("You are eligible");
}
```

### if-else Statement

```javascript
let marks = 40;

if (marks >= 33) {
    console.log("Pass");
} else {
    console.log("Fail");
}
```

### if-else-if Statement

```javascript
let marks = 85;

if (marks >= 90) {
    console.log("Grade A+");
}
else if (marks >= 80) {
    console.log("Grade A");
}
else if (marks >= 60) {
    console.log("Grade B");
}
else {
    console.log("Grade C");
}
```

## 4. Switch Statement

The switch statement is used when we have multiple possible cases.

```javascript
let day = 3;

switch (day) {

    case 1:
        console.log("Monday");
        break;

    case 2:
        console.log("Tuesday");
        break;

    case 3:
        console.log("Wednesday");
        break;

    default:
        console.log("Invalid Day");

}
```

## 5. Loops in JavaScript

Loops are used to execute a block of code repeatedly.

### For Loop

Used when the number of repetitions is known.

```javascript
for (let i = 1; i <= 5; i++) {

    console.log(i);

}
```

### While Loop

Executes code while a condition is true.

```javascript
let i = 1;

while (i <= 5) {

    console.log(i);

    i++;

}
```

### Do-While Loop

Executes the code at least once before checking the condition.

```javascript
let i = 1;

do {

    console.log(i);

    i++;

} while (i <= 5);
```

### For...of Loop

Used to iterate over iterable values such as arrays and strings.

```javascript
let fruits = ["Apple", "Mango", "Banana"];

for (let fruit of fruits) {

    console.log(fruit);

}
```

### For...in Loop

Used to iterate over enumerable object property keys.

```javascript
let student = {
    name: "Baljinder",
    age: 20
};

for (let key in student) {

    console.log(key, student[key]);

}
```

## 6. JavaScript String

A string is a collection of characters enclosed in single quotes, double quotes or backticks.

```javascript
let name = "Baljinder";

let city = 'Ludhiana';

let message = `Welcome ${name}`;
```

### String Properties

**length**

```javascript
let text = "JavaScript";

console.log(text.length);
```

### String Methods

```javascript
let str = "Hello JavaScript";

console.log(str.length);

console.log(str.toUpperCase());

console.log(str.toLowerCase());

console.log(str.charAt(0));

console.log(str.indexOf("Java"));

console.log(str.lastIndexOf("a"));

console.log(str.includes("Script"));

console.log(str.startsWith("Hello"));

console.log(str.endsWith("Script"));

console.log(str.slice(0, 5));

console.log(str.substring(0, 5));

console.log(str.replace("Hello", "Welcome"));

console.log(str.repeat(2));

console.log(str.trim());

console.log(str.split(" "));
```

### String Concatenation

```javascript
let firstName = "Baljinder";

let lastName = "Kaur";

let fullName = firstName + " " + lastName;

console.log(fullName);
```

### Template Literals

```javascript
let name = "Baljinder";

let age = 20;

console.log(`My name is ${name} and my age is ${age}`);
```

## 7. JavaScript String Object

JavaScript strings can also be created using the String constructor.

```javascript
let name = new String("Baljinder");

console.log(name.toString());

console.log(name.valueOf());

console.log(name.length);
```

**Note:** Prefer string literals such as `"Hello"` instead of `new String("Hello")`.

## 8. PHP Buttons in Tables

PHP can display database records in an HTML table with Edit and Delete buttons.

### PHP Code

```php
<?php

include 'db.php';

$sql = "SELECT * FROM students";

$result = mysqli_query($conn, $sql);

?>

<table border="1" cellpadding="10">

<tr>
    <th>ID</th>
    <th>Name</th>
    <th>Email</th>
    <th>Action</th>
</tr>

<?php while ($row = mysqli_fetch_assoc($result)) { ?>

<tr>

    <td><?php echo $row['id']; ?></td>

    <td><?php echo htmlspecialchars($row['name']); ?></td>

    <td><?php echo htmlspecialchars($row['email']); ?></td>

    <td>

        <a href="edit.php?id=<?php echo $row['id']; ?>">
            <button type="button">Edit</button>
        </a>

        <form action="delete.php" method="POST"
        style="display:inline;">

            <input type="hidden"
            name="id"
            value="<?php echo $row['id']; ?>">

            <button type="submit"
            onclick="return confirm('Are you sure?')">
                Delete
            </button>

        </form>

    </td>

</tr>

<?php } ?>

</table>
```

### Delete Record – delete.php

```php
<?php

include 'db.php';

if (isset($_POST['id'])) {

    $id = (int) $_POST['id'];

    $stmt = mysqli_prepare(
        $conn,
        "DELETE FROM students WHERE id = ?"
    );

    mysqli_stmt_bind_param($stmt, "i", $id);

    if (mysqli_stmt_execute($stmt)) {

        header("Location: index.php");
        exit;

    } else {

        echo "Delete Failed";

    }

}

?>
```

**Important:** In a production website, use CSRF protection for delete operations and perform authorization checks. Use POST rather than GET for destructive actions.

---

# DAY 14 – JavaScript Arrays and Their Operations

## 1. Introduction to Arrays

An array is a special variable that stores multiple values in a single variable.

Example:

```javascript
let fruits = ["Apple", "Mango", "Banana", "Orange"];

console.log(fruits);
```

## 2. Accessing Array Elements

Array indexing starts from 0.

```javascript
let fruits = ["Apple", "Mango", "Banana"];

console.log(fruits[0]);

console.log(fruits[1]);

console.log(fruits[2]);
```

## 3. Array Length

The length property returns the total number of elements.

```javascript
let numbers = [10, 20, 30, 40];

console.log(numbers.length);
```

## 4. Adding Elements

### push()

Adds an element at the end.

```javascript
let fruits = ["Apple", "Mango"];

fruits.push("Banana");

console.log(fruits);
```

### unshift()

Adds an element at the beginning.

```javascript
fruits.unshift("Orange");

console.log(fruits);
```

## 5. Removing Elements

### pop()

Removes the last element.

```javascript
let fruits = ["Apple", "Mango", "Banana"];

fruits.pop();

console.log(fruits);
```

### shift()

Removes the first element.

```javascript
fruits.shift();

console.log(fruits);
```

## 6. splice()

Adds, removes or replaces array elements.

```javascript
let fruits = ["Apple", "Mango", "Banana"];

fruits.splice(1, 1);

console.log(fruits);
```

### Adding Using splice()

```javascript
let fruits = ["Apple", "Banana"];

fruits.splice(1, 0, "Mango");

console.log(fruits);
```

## 7. slice()

Returns a selected portion of an array without changing the original array.

```javascript
let fruits = ["Apple", "Mango", "Banana", "Orange"];

let result = fruits.slice(1, 3);

console.log(result);
```

## 8. concat()

Combines two or more arrays.

```javascript
let a = [10, 20];

let b = [30, 40];

let result = a.concat(b);

console.log(result);
```

## 9. join()

Converts an array into a string.

```javascript
let fruits = ["Apple", "Mango", "Banana"];

console.log(fruits.join(", "));
```

## 10. indexOf()

Returns the index of an element.

```javascript
let fruits = ["Apple", "Mango", "Banana"];

console.log(fruits.indexOf("Mango"));
```

## 11. includes()

Checks whether an element exists in an array.

```javascript
let numbers = [10, 20, 30];

console.log(numbers.includes(20));
```

## 12. reverse()

Reverses the array.

```javascript
let numbers = [1, 2, 3, 4];

numbers.reverse();

console.log(numbers);
```

## 13. sort()

Sorts the elements of an array.

```javascript
let fruits = ["Mango", "Apple", "Banana"];

fruits.sort();

console.log(fruits);
```

### Sorting Numbers

```javascript
let numbers = [40, 10, 100, 5];

numbers.sort((a, b) => a - b);

console.log(numbers);
```

### Descending Order

```javascript
numbers.sort((a, b) => b - a);

console.log(numbers);
```

## 14. forEach()

Executes a function for every array element.

```javascript
let numbers = [10, 20, 30];

numbers.forEach(function(num) {

    console.log(num);

});
```

## 15. map()

Creates a new array by applying an operation to every element.

```javascript
let numbers = [1, 2, 3, 4];

let result = numbers.map(num => num * 2);

console.log(result);
```

## 16. filter()

Returns elements that satisfy a condition.

```javascript
let numbers = [10, 15, 20, 25, 30];

let result = numbers.filter(num => num > 20);

console.log(result);
```

## 17. find()

Returns the first element satisfying a condition.

```javascript
let numbers = [10, 20, 30, 40];

let result = numbers.find(num => num > 20);

console.log(result);
```

## 18. reduce()

Reduces an array to a single value.

```javascript
let numbers = [10, 20, 30, 40];

let total = numbers.reduce((sum, num) => sum + num, 0);

console.log(total);
```

## 19. some() and every()

### some()

Returns true if at least one element satisfies the condition.

```javascript
let numbers = [10, 20, 30];

console.log(numbers.some(num => num > 25));
```

### every()

Returns true if all elements satisfy the condition.

```javascript
let numbers = [10, 20, 30];

console.log(numbers.every(num => num > 5));
```

## 20. Array.isArray()

Checks whether a variable is an array.

```javascript
let fruits = ["Apple", "Mango"];

console.log(Array.isArray(fruits));
```

---

# DAY 15 – JavaScript Functions and Built-in Functions

## 1. Introduction to Functions

A function is a reusable block of code that performs a specific task.

Functions help reduce code repetition and make programs easier to understand.

### Syntax

```javascript
function functionName() {

    // Code to execute

}

functionName();
```

## 2. Function Without Parameters

```javascript
function greet() {

    console.log("Hello World");

}

greet();
```

## 3. Function With Parameters

Parameters are variables passed inside the function definition.

```javascript
function addition(a, b) {

    console.log(a + b);

}

addition(10, 20);
```

## 4. Function With Return Value

The return statement sends a value back from the function.

```javascript
function addition(a, b) {

    return a + b;

}

let result = addition(10, 20);

console.log(result);
```

## 5. Function Expression

A function can be stored inside a variable.

```javascript
const greet = function() {

    console.log("Welcome");

};

greet();
```

## 6. Arrow Function

Arrow functions provide a shorter syntax for writing functions.

```javascript
const addition = (a, b) => {

    return a + b;

};

console.log(addition(10, 20));
```

Short form:

```javascript
const square = num => num * num;

console.log(square(5));
```

## 7. Anonymous Function

An anonymous function is a function without a name.

```javascript
setTimeout(function() {

    console.log("Hello JavaScript");

}, 1000);
```

## 8. Callback Function

A callback function is a function passed as an argument to another function.

```javascript
function greet(name, callback) {

    console.log("Hello " + name);

    callback();

}

function message() {

    console.log("Welcome to JavaScript");

}

greet("Baljinder", message);
```

## 9. Built-in JavaScript Functions

JavaScript provides many predefined functions.

### Number Functions

```javascript
let num = 10.75;

console.log(parseInt(num));

console.log(parseFloat("20.50"));

console.log(Number("100"));

console.log(isNaN("Hello"));

console.log(isFinite(100));

console.log(Math.round(10.5));

console.log(Math.floor(10.9));

console.log(Math.ceil(10.1));

console.log(Math.max(10, 20, 30));

console.log(Math.min(10, 20, 30));

console.log(Math.sqrt(25));

console.log(Math.pow(2, 3));

console.log(Math.abs(-10));

console.log(Math.random());
```

### String Functions

```javascript
let str = "Hello JavaScript";

console.log(str.length);

console.log(str.toUpperCase());

console.log(str.toLowerCase());

console.log(str.charAt(0));

console.log(str.indexOf("Java"));

console.log(str.includes("Script"));

console.log(str.slice(0, 5));

console.log(str.replace("Hello", "Welcome"));

console.log(str.trim());

console.log(str.split(" "));
```

### Date Functions

```javascript
let today = new Date();

console.log(today);

console.log(today.getDate());

console.log(today.getMonth() + 1);

console.log(today.getFullYear());

console.log(today.getDay());

console.log(today.getHours());

console.log(today.getMinutes());

console.log(today.getSeconds());
```

**Note:** JavaScript months start from 0, so January is 0 and December is 11.

## 10. Functions with Strings

Example: Count the length of a string.

```javascript
function countString(str) {

    return str.length;

}

console.log(countString("JavaScript"));
```

### Reverse a String

```javascript
function reverseString(str) {

    return str.split("").reverse().join("");

}

console.log(reverseString("Hello"));
```

### Convert String into Uppercase

```javascript
function uppercase(str) {

    return str.toUpperCase();

}

console.log(uppercase("hello"));
```

### Check Palindrome

```javascript
function palindrome(str) {

    let reverse = str.split("").reverse().join("");

    return str === reverse;

}

console.log(palindrome("madam"));
```

## 11. Functions with Numbers

### Addition

```javascript
function addition(a, b) {

    return a + b;

}

console.log(addition(10, 20));
```

### Find Square

```javascript
function square(num) {

    return num * num;

}

console.log(square(5));
```

### Find Even or Odd

```javascript
function checkEvenOdd(num) {

    if (num % 2 === 0) {

        return "Even Number";

    } else {

        return "Odd Number";

    }

}

console.log(checkEvenOdd(10));
```

### Find Factorial

```javascript
function factorial(num) {

    let fact = 1;

    for (let i = 1; i <= num; i++) {

        fact = fact * i;

    }

    return fact;

}

console.log(factorial(5));
```

### Find Maximum Number

```javascript
function maximum(a, b) {

    return Math.max(a, b);

}

console.log(maximum(10, 20));
```

---
git add .
git commit -m "Upload training Files"
git push origin main
