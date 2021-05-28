<p>For this project, you will write a Java program that processes all text files in a directory and its subdirectories, cleans and parses the text into <a href="https://en.wikipedia.org/wiki/Stemming">word stems</a>, and builds an in-memory <a href="https://en.wikipedia.org/wiki/Inverted_index">inverted index</a> to store the mapping from word stems to the documents and position within those documents where those word stems were found.</p>

<p>For example, suppose we have the following mapping stored in our inverted index:</p>

<div class="language-json highlighter-rouge"><div class="highlight"><pre class="highlight"><code><span class="p">{</span><span class="w">
	</span><span class="nl">"capybara"</span><span class="p">:</span><span class="w"> </span><span class="p">{</span><span class="w">
		</span><span class="nl">"input/mammals.txt"</span><span class="p">:</span><span class="w"> </span><span class="p">[</span><span class="w">
			</span><span class="mi">11</span><span class="w">
		</span><span class="p">]</span><span class="w">
	</span><span class="p">},</span><span class="w">
	</span><span class="nl">"platypus"</span><span class="p">:</span><span class="w"> </span><span class="p">{</span><span class="w">
		</span><span class="nl">"input/dangerous/venomous.txt"</span><span class="p">:</span><span class="w"> </span><span class="p">[</span><span class="w">
			</span><span class="mi">2</span><span class="w">
		</span><span class="p">],</span><span class="w">
		</span><span class="nl">"input/mammals.txt"</span><span class="p">:</span><span class="w"> </span><span class="p">[</span><span class="w">
			</span><span class="mi">3</span><span class="p">,</span><span class="w">
			</span><span class="mi">8</span><span class="w">
		</span><span class="p">]</span><span class="w">
	</span><span class="p">}</span><span class="w">
</span><span class="p">}</span><span class="w">
</span></code></pre></div></div>

<p>This indicates that after processing the word stems from files, the word <code class="language-plaintext highlighter-rouge">capybara</code> is found in the file <code class="language-plaintext highlighter-rouge">input/mammals.html</code> in position 11. The word <code class="language-plaintext highlighter-rouge">platypus</code> is found in two files, <code class="language-plaintext highlighter-rouge">input/mammals.html</code> and <code class="language-plaintext highlighter-rouge">input/dangerous/venomous.html</code>. In the file <code class="language-plaintext highlighter-rouge">input/mammals.html</code>, the word <code class="language-plaintext highlighter-rouge">platypus</code> appears twice in positions <code class="language-plaintext highlighter-rouge">3</code> and <code class="language-plaintext highlighter-rouge">8</code>. In file <code class="language-plaintext highlighter-rouge">input/dangerous/venomous.html</code>, the word <code class="language-plaintext highlighter-rouge">platypus</code> is in position <code class="language-plaintext highlighter-rouge">2</code> in the file.</p>

<p>The process of stemming reduces a word to a base form (or “stem”), so that words like <code class="language-plaintext highlighter-rouge">interesting</code>, <code class="language-plaintext highlighter-rouge">interested</code>, and <code class="language-plaintext highlighter-rouge">interests</code> all map to the stem <code class="language-plaintext highlighter-rouge">interest</code>. Stemming is a common preprocessing step in many web search engines.</p>

<h2 id="functionality">Functionality</h2>

<p>The core functionality of your project must satisfy the following requirements:</p>

<ul>
  <li>
    <p>Process command-line arguments to determine the input to process and output to produce. See the <a href="#input">Input</a> and <a href="#output">Output</a> sections below for specifics.</p>
  </li>
  <li>
    <p>Create a custom <strong>inverted index</strong> data structure that stores a mapping from a word stem to the location(s) the word was found, and the position(s) in that file the word is located. The positions should start at 1. <em>This will require nesting multiple built-in data structures.</em></p>
  </li>
  <li>
    <p>If provided a directory as input, find all files within that directory and all subdirectories and parse each text file found. Any files that end in the <code class="language-plaintext highlighter-rouge">.text</code> or <code class="language-plaintext highlighter-rouge">.txt</code> extension (case insensitive) should be considered a text file. If provided a single file as input, only parse that individual file (regardless of its extension).</p>

    <ul>
      <li>Use the <code class="language-plaintext highlighter-rouge">UTF-8</code> character encoding for all file processing, including reading and writing.</li>
    </ul>
  </li>
  <li>
    <p>Process text files into word stems by removing any non-letter symbols (including digits, punctuation, accents, special characters), convert the remaining alphabetic characters to lowercase, split the text into words by whitespace, and then stem the word using the <a href="https://opennlp.apache.org/">Apache OpenNLP</a> toolkit.</p>

    <ul>
      <li>
        <p>Use the regular expression <code class="language-plaintext highlighter-rouge">(?U)[^\\p{Alpha}\\p{Space}]+</code> to remove special characters from text.</p>
      </li>
      <li>
        <p>Use the regular expression <code class="language-plaintext highlighter-rouge">(?U)\\p{Space}+</code> to split text into words by whitespace.</p>
      </li>
      <li>
        <p>Use the <a href="https://opennlp.apache.org/docs/1.9.3/apidocs/opennlp-tools/opennlp/tools/stemmer/snowball/SnowballStemmer.html">SnowballStemmer</a> English stemming algorithm in OpenNLP to stem words.</p>
      </li>
    </ul>
  </li>
  <li>
    <p>If the appropriate command-line arguments are provided, output the inverted index in pretty <a href="https://en.wikipedia.org/wiki/JSON">JSON</a> format. See the <a href="#output">Output</a> section below for specifics.</p>
  </li>
  <li>
    <p>Output user-friendly error messages in the case of exceptions or invalid input. Under no circumstance should your <code class="language-plaintext highlighter-rouge">main()</code> method output a stack trace to the user!</p>
  </li>
</ul>

<p>The functionality of your project will be evaluated with the <code class="language-plaintext highlighter-rouge">Project1Test.java</code> group of JUnit tests.</p>

<h2 id="input">Input</h2>

<p>Your <code class="language-plaintext highlighter-rouge">main</code> method must be placed in a class named <code class="language-plaintext highlighter-rouge">Driver</code>. The <code class="language-plaintext highlighter-rouge">Driver</code> class should accept the following command-line arguments:</p>

<ul>
  <li>
    <p><code class="language-plaintext highlighter-rouge">-text path</code> where the flag <code class="language-plaintext highlighter-rouge">-text</code> indicates the next argument is a path to either a single file or a directory. If the value is a file, open and process that file regardless of its extension. If the value is a directory, find and process all of the text files (with <code class="language-plaintext highlighter-rouge">.txt</code> and <code class="language-plaintext highlighter-rouge">.text</code> extensions) in that directory and its subdirectories.</p>
  </li>
  <li>
    <p><code class="language-plaintext highlighter-rouge">-index path</code> where the flag <code class="language-plaintext highlighter-rouge">-index</code> is an <em>optional</em> flag that indicates the next argument is the path to use for the inverted index output file. If the <code class="language-plaintext highlighter-rouge">path</code> argument is not provided, use <code class="language-plaintext highlighter-rouge">index.json</code> as the default output path. If the <code class="language-plaintext highlighter-rouge">-index</code> flag is provided, <em>always</em> generate output even if it is empty. If the <code class="language-plaintext highlighter-rouge">-index</code> flag is not provided, do not produce an output file.</p>
  </li>
</ul>

<p>The command-line flag/value pairs may be provided in any order. Do not convert paths to absolute form when processing command-line input!</p>

<h2 id="output">Output</h2>

<p>All output will be produced in “pretty” JSON format using <code class="language-plaintext highlighter-rouge">\t</code> tab characters for indentation. According to the <a href="http://json.org/">JSON standard</a>, numbers like integers should never be quoted. Any string or object key, however, should always be surrounded by <code class="language-plaintext highlighter-rouge">"</code> quotes. Objects (similar to maps) should use curly braces <code class="language-plaintext highlighter-rouge">{</code> and <code class="language-plaintext highlighter-rouge">}</code> and arrays should use square brackets <code class="language-plaintext highlighter-rouge">[</code> and <code class="language-plaintext highlighter-rouge">]</code>. Make sure there are no trailing commas after the last element.</p>

<p>The paths should be output in the form they were originally provided. The tests use normalized relative paths, so the output should also be normalized relative paths. As long as command-line parameters are not converted to absolute form, this should be the default output provided by the path object.</p>

<p>The contents of your inverted index should be output in alphabetically sorted order as a nested JSON object using a “pretty” format. For example:</p>

<div class="language-plaintext highlighter-rouge"><div class="highlight"><pre class="highlight"><code>{
	"capybara": {
		"input/mammals.txt": [
			11
		]
	},
	"platypus": {
		"input/dangerous/venomous.txt": [
			2
		],
		"input/mammals.txt": [
			3,
			8
		]
	}
}
</code></pre></div></div>

<p>The project tests account for different path separators (forward slash <code>/</code> for Linux/Mac systems, and backward slash <code>\</code> for Windows systems). Your code does <strong>not</strong> have to convert between the two!</p>

<h2 id="examples">Examples</h2>

<p>The following are a few examples (non-comprehensive) to illustrate the usage of the command-line arguments that can be passed to your <code class="language-plaintext highlighter-rouge">Driver</code> class via a “Run Configuration” in Eclipse, assuming you followed the <a href="/guides/projects/project-testing.html#running-driver">Running Driver</a> guide to setup the working directory to the <code class="language-plaintext highlighter-rouge">project-tests</code> directory.</p>

<p>Consider the following example:</p>

<div class="language-plaintext highlighter-rouge"><div class="highlight"><pre class="highlight"><code>-text "input/text/simple/hello.txt"
-index "actual/index-simple-hello.json"
</code></pre></div></div>

<p>The above arguments indicate that <code class="language-plaintext highlighter-rouge">Driver</code> should build an inverted index from the single <code class="language-plaintext highlighter-rouge">hello.txt</code> file in the <code class="language-plaintext highlighter-rouge">input/text/simple</code> subdirectory of the current working directory, and output the inverted index as JSON to the <code class="language-plaintext highlighter-rouge">index-simple-hello.json</code> file in the <code class="language-plaintext highlighter-rouge">actual</code> subdirectory.</p>

<div class="language-plaintext highlighter-rouge"><div class="highlight"><pre class="highlight"><code>-text "input/text/simple/" -index
</code></pre></div></div>

<p>The above arguments indicate that <code class="language-plaintext highlighter-rouge">Driver</code> should build an inverted index from all of the text files found in the <code class="language-plaintext highlighter-rouge">text/simple</code> subdirectory of the current working directory, and output the inverted index as JSON to the default path <code class="language-plaintext highlighter-rouge">index.json</code> in the current working directory.</p>

<div class="language-plaintext highlighter-rouge"><div class="highlight"><pre class="highlight"><code>-text "input/text/simple/"
</code></pre></div></div>

<p>The above arguments indicate that <code class="language-plaintext highlighter-rouge">Driver</code> should build an inverted index from all of the text files found in the <code class="language-plaintext highlighter-rouge">input/text/simple</code> subdirectory of the current working directory, but it should <strong>NOT</strong> produce an output file. It must still build the inverted index however! (This will be useful in the future when we add the ability to search.)</p>

<h2 id="hints">Hints</h2>

<p>It is important to develop the project iteratively. In fact, you may already have certain components complete thanks to the homework assignments. One possible breakdown of tasks are:</p>

<ul>
  <li>
    <p>Create code that handles parsing command-line arguments into flag/value pairs, and supports default values if a flag is missing a value. This is similar functionality as your <code class="language-plaintext highlighter-rouge">ArgumentMap</code> homework assignment.</p>
  </li>
  <li>
    <p>Create code that is able to traverse a directory and return a list of all the text files found within that directory. The <a href="https://docs.oracle.com/javase/tutorial/essential/io/fileio.html">File I/O (Featuring NIO.2)</a> tutorials might be useful for this. This is similar functionality as your <code class="language-plaintext highlighter-rouge">TextFileFinder</code> homework assignment.</p>
  </li>
  <li>
    <p>Create code that is able to parse text into words, including converting that text to lowercase, replacing special characters and digits, splitting that text into words by whitespaces, and finally stemming the words. This is similar functionality as your <code class="language-plaintext highlighter-rouge">TextFileStemmer</code> homework assignment.</p>
  </li>
  <li>
    <p>Create code that handles storing a word, file path, and location into an inverted index data structure. This is similar functionality (but not exactly the same) as your <code class="language-plaintext highlighter-rouge">TextFileIndex</code> homework assignment.</p>
  </li>
  <li>
    <p>Create code that is capable of writing a nested data structure (matching your inverted index data structure) to a file in JSON format. This is similar functionality as your <code class="language-plaintext highlighter-rouge">SimpleJsonWriter</code> homework assignment.</p>
  </li>
</ul>

<p>Test each part of your project code. Keep in mind the tests provided only test the final output of your Java program. <strong>You are responsible for testing the individual components of your code.</strong></p>

<p>You can use and modify homework assignments for this project. However, make sure they are passing all of the tests before using.</p>

<p>Once you have the above components working, then you can work on integrating your code together. This part must still be done iteratively! Do not try to combine all of the code at once. First, work on being able to traverse a directory based on command-line parameters. Then, clean the text files found and output the cleaned words to the console. Finally, add those words to the index and write that index as JSON.</p>

<p class="notification"><i class="fas fa-info-circle"></i> These hints may or may not be useful depending on your approach. Do not be overly concerned if you do not find these hints helpful for your approach for this project.</p>
