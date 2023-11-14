* Line 1- 2: Sets the margin of the body element to zero, removing any default margin that might be applied by browsers.
* Line 3 - 7: Specifies the preferred font family for the text content inside the body. The list provides a fallback mechanism, attempting to use the first available font and moving down the list if the previous ones are not available.
* Line 10: Defines the font family for code elements, which are typically used to display inline code snippets.
* Line 11 - 12:
    - Font Family List: The font-family property specifies a prioritized list of font family names to be applied to the code element.
    - Font Fallback: If the preferred font "source-code-pro" is not available, it will attempt to use the next font in the list, and so on. The final fallback is the generic monospace font family.
    - Specific Font Names: The specified fonts include "source-code-pro," followed by platform-specific monospaced fonts like Menlo, Monaco, Consolas, 'Courier New', and a generic monospace font.
* Line 14: The :root pseudo-class is used to define custom properties (variables) that can be used throughout the stylesheet.
* Line 15: --light is assigned the value #eee, representing a light background color.
* Line 16: --dark is assigned the value #342F4E, representing a dark background color.
* Line 17: --darker is assigned the value #262336, representing an even darker background color.
* Line 18: --blue is assigned the value #61DAFB, representing a shade of blue.
* Line 19: --crimson is assigned the value #DB3052, representing a shade of crimson or red.
* Line 23: Ensures that there is no default margin around any HTML element. This can help in achieving a consistent layout.
* Line 24: Ensures that there is no default padding inside any HTML element. This can help in achieving a consistent layout without unwanted spacing.
* Line 25: Changes the box model to include the padding and border within the width and height of an element. This can simplify layout calculations.
* Line 26: Specifies the preferred font family for text content. If 'Fira sans' is not available, it falls back to a generic sans-serif font.
* Line 29: Targets the body element in the HTML document.
* Line 30: Sets the background color of the body element to the value of the custom property --darker.
* Line 33: Targets elements with the class .App in the HTML document.
* Line 34: Sets the text color of elements with the class .App to the value of the custom property --light.
* Line 35: Centers the text content horizontally within elements with the class .App.
* Line 36: Adds a top padding of 4 rem units to elements with the class .App. This creates space at the top of the element's content.
* Line 39:Targets all h1 elements in the HTML document.
* Line 40: font-size: 2.5rem; sets the font size of h1 elements to 2.5 rem units. This determines the size of the text.
* Line 41: Text-transform: uppercase; transforms the text in h1 elements to uppercase, making all letters capitalized.
* Line 42: Adds a bottom margin of 1 rem unit to h1 elements. This creates space below the h1 element, separating it from the content below.
* Line 45: Targets elements with the class .recipes in the HTML document.
* Line 46: Sets the layout of the .recipes elements to a grid container.
* Line 47: Restricts the maximum width of the grid container to 1024 pixels.
* Line 48: Sets margins for the .recipes elements. It has a top margin of 2 rem, centering horizontally (auto for left and right margins), and no bottom margin (0).
* Line 49: Sets the grid columns. It uses the auto-fill keyword to create as many columns as can fit the container, with each column having a minimum size of 320 pixels and a maximum of 1fr (equal distribution of available space).
* Line 50: Adds a gap of 1 rem between grid items, both horizontally and vertically.
* Line 53: Targets elements with the class .recipe in the HTML document.
* Line 54: Sets the background color of .recipe elements to the value of the custom property --dark.
* Line 55: Adds 1 rem of padding to all sides of .recipe elements. This creates space between the content and the element's border.
* Line 56: Rounds the corners of .recipe elements, giving them a slightly rounded appearance. The value of 0.5 rem determines the radius of the corners.
* Line 57: Aligns the text content inside .recipe elements to the left.
* Line 60: Targets all <button> elements in the HTML document.
* Line 61 - 64: Appearance: none;, background: none;, border: none;, and outline: none; are used to remove default browser styling for buttons. This provides a clean slate for styling.
* Line 65: Changes the mouse cursor to a pointer when hovering over the button, indicating that it is clickable.
* Line 67: Sets the text color of the button to the value of the custom property --darker.
* Line 68: Makes the text bold.
* Line 69: Transforms the text in the button to uppercase, making all letters capitalized.
* Line 71: Adds padding of 0.5 rem to the top and bottom, and 1 rem to the left and right of the button text.
* Line 72: Rounds the corners of the button, giving it a slightly rounded appearance.
* Line 73: Sets the background color of the button to the value of the custom property --blue.
* Line 76: Targets elements with the class .buttons in the HTML document.
* Line 77: Makes the .buttons elements a flex container, allowing for flexible layout and alignment of its children.
* Line 78: Aligns the items (children) of the flex container along the vertical axis, centering them vertically.
* Line 79: Adds a top margin of 2 rem units to the .buttons elements. This creates space above the container.
* Line 80: Adjusts the left margin of the .buttons elements by -0.5 rem units. This may be used for fine-tuning the positioning of the container.
* Line 83: Targets <button> elements that are children of elements with the class .buttons in the HTML document.
* Line 84: Sets the margin for the buttons. It applies 0 margin to the top and bottom and 0.5 rem margin to the left and right. This creates space between adjacent buttons.
* Line 87: Targets <button> elements with the class .remove in the HTML document.
* Line 88: Sets the text color of the .remove buttons to the value of the custom property --light.
* Line 89: Sets the background color of the .remove buttons to the value of the custom property --crimson.
* Line 92: Targets all h4 elements in the HTML document.
* Line 93: Adds a bottom margin of 1 rem unit to h4 elements. This creates space below the h4 element, separating it from the content below.
* Line 94: Adds a top margin of 2 rem units to h4 elements. This creates space above the h4 element, separating it from the content above.
* Line 97: Targets both <ol> (ordered list) and <ul> (unordered list) elements in the HTML document.
* Line 98: Removes the default list styling (such as bullets for unordered lists and numbers for ordered lists) from both <ol> and <ul> elements.
* Line 101:Targets all <li> (list item) elements in the HTML document.
* Line 102: Sets the line height of the text content within <li> elements to 1.4 times the font size. This property affects the spacing between lines of text.
* Line 105: Targets elements with the class .popup in the HTML document.
* Line 106: Positions the .popup element relative to the viewport, so it stays in the same place even when the page is scrolled.
* Line 107 - 110: Ensures the .popup element covers the entire viewport.
* Line 111: Sets the background color of the .popup with a semi-transparent black color (rgba), creating an overlay effect.
* Line 112 - 114: display: flex;, align-items: center;, and justify-content: center; use Flexbox to vertically and horizontally center the content of the .popup element.
* Line 115: Sets the stacking order of the .popup element, ensuring it appears above other elements on the page.
* Line 116: Aligns the text content inside the .popup element to the left.
* Line 119: Targets elements with the class .popup-inner in the HTML document.
* Line 120: Sets the background color of the .popup-inner element to the value of the custom property --dark.
* Line 121: Adds 1 rem of padding to all sides of the .popup-inner element. This creates space between the content and the element's border.
* Line 122: Rounds the corners of the .popup-inner element, giving it a slightly rounded appearance.
* Line 123: Ensures that the .popup-inner element spans the entire width of its container.
* Line 124: limits the maximum width of the .popup-inner element to 480 pixels.
* Line 125: Allows the content to be scrollable if it exceeds the dimensions of the .popup-inner element.
* Line 126: Limits the maximum height of the .popup-inner element to the viewport height (100vh) minus 4 rem units. This helps ensure that the content is scrollable within the available space.
* Line 129: Targets <h2> elements that are descendants of elements with the class .popup in the HTML document.
* Line 130: Adds a bottom margin of 1 rem unit to <h2> elements inside the .popup container. This creates space below the <h2> element, separating it from the content below.
* Line 133: Targets elements with the class .form-group in the HTML document.
* Line 134: Adds a bottom margin of 1 rem unit to elements with the class .form-group. This creates space below these elements, separating them from the content below and providing vertical spacing.
* Line 137: Targets elements with the class .form-group in the HTML document.
* Line 138: Adds a bottom margin of 1 rem unit to elements with the class .form-group. This creates space below these elements, separating them from the content below and providing vertical spacing.
* Line 141: Targets both <input> and <textarea> elements in the HTML document.
* Line 142: Makes both input and textarea elements block-level, causing them to start on a new line and take up the full width available.
* Line 143: Makes both elements fill the entire width of their container.
* Line 144: Adds 0.5 rem of padding to all sides of both elements, providing space between the content and the element's border.
* Line 145: Allows users to vertically resize the <textarea> element.
* Line 146: Limits the maximum height of the <textarea> element to 200 pixels.
* Line 147: Adds a bottom margin of 0.5 rem units to both input and textarea elements. This creates space below these elements, separating them from the next form element.
* Line 150: Targets <label> elements that are descendants of elements with the class .form-group in the HTML document.
* Line 151: Makes the selected <label> elements block-level, causing them to start on a new line and take up the full width available.
* Line 152: Adds a bottom margin of 0.5 rem units to the selected <label> elements. This creates space below the labels, separating them from the content below and providing vertical spacing.
* Line 155: Targets <button> elements that are descendants of elements with the class .form-group in the HTML document.
* Line 156: Adds a top margin of 1 rem unit to the selected <button> elements. This creates space above the buttons, separating them from the content above and providing vertical spacing.

```css
1 body {
2  margin: 0;
3  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', 'Roboto', 'Oxygen',
4    'Ubuntu', 'Cantarell', 'Fira Sans', 'Droid Sans', 'Helvetica Neue',
5    sans-serif;
6  -webkit-font-smoothing: antialiased;
7  -moz-osx-font-smoothing: grayscale;
8 }
9
10 code {
11  font-family: source-code-pro, Menlo, Monaco, Consolas, 'Courier New',
12    monospace;
13 }
14 :root {
15  --light: #eee;
16  --dark: #342F4E;
17  --darker: #262336;
18  --blue: #61DAFB;
19  --crimson: #DB3052;
20 }
21
22 * {
23  margin: 0;
24  padding: 0;
25  box-sizing: border-box;
26  font-family: 'Fira sans', sans-serif;
27 }
28
29 body {
30  background-color: var(--darker);
31 }
32
33 .App {
34  color: var(--light);
35  text-align: center;
36  padding-top: 4rem;
37 }
38
39 h1 {
40  font-size: 2.5rem;
41  text-transform: uppercase;
42  margin-bottom: 1rem;
43 }
44
45 .recipes {
46  display: grid;
47  max-width: 1024px;
48  margin: 2rem auto 0;
49  grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
50  grid-gap: 1rem;
51 }
52
53 .recipe {
54  background-color: var(--dark);
55  padding: 1rem;
56  border-radius: 0.5rem;
57  text-align: left;
58 }
59
60 button {
61  appearance: none;
62  background: none;
63  border: none;
64  outline: none;
65  cursor: pointer;
66
67  color: var(--darker);
68  font-weight: bold;
69  text-transform: uppercase;
70
71  padding: 0.5rem 1rem;
72  border-radius: 0.25rem;
73  background-color: var(--blue);
74 }
75
76 .buttons {
77  display: flex;
78  align-items: center;
79  margin-top: 2rem;
80  margin-left: -0.5rem;
81 }
82
83 .buttons button {
84  margin: 0 0.5rem;
85 }
86
87 button.remove {
88  color: var(--light);
89  background-color: var(--crimson);
90 }
91
92 h4 {
93  margin-bottom: 1rem;
94  margin-top: 2rem;
95 }
96
97 ol, ul {
98  list-style: none;
99 }
100
101 li {
102  line-height: 1.4;
103 }
104
105 .popup {
106  position: fixed;
107  top: 0;
108  left: 0;
109  width: 100%;
110  height: 100%;
111  background-color: rgba(0, 0, 0, 0.5);
112  display: flex;
113  align-items: center;
114  justify-content: center;
115  z-index: 10;
116  text-align: left;
117 }
118
119 .popup-inner {
120  background-color: var(--dark);
121  padding: 1rem;
122  border-radius: 0.5rem;
123  width: 100%;
124  max-width: 480px;
125  overflow: auto;
126  max-height: calc(100vh - 4rem);
127 }
128
129 .popup h2 {
130  margin-bottom: 1rem;
131 }
132
133 .form-group {
134  margin-bottom: 1rem;
135 }
136
137 .form-group:last-of-type {
138  margin-bottom: 0;
139 }
140
141 input, textarea {
142  display: block;
143  width: 100%;
144  padding: 0.5rem;
145  resize: vertical;
146  max-height: 200px;
147  margin-bottom: 0.5rem;
148 }
149
150 .form-group label {
151  display: block;
152  margin-bottom: 0.5rem;
153 }
154
155 .form-group button {
156  margin-top: 1rem;
157 }
```