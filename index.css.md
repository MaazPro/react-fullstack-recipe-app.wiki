* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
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