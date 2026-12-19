
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Caesar Cipher | Information Security Project</title>

<style>
* {
    box-sizing: border-box;
    scroll-behavior: smooth;
}

body {
    margin: 0;
    font-family: Arial, sans-serif;
    background: #10091f;
    color: #f5edff;
    line-height: 1.7;
}

header {
    text-align: center;
    padding: 35px 15px;
    background: linear-gradient(135deg,#25113f,#642ca0);
}

header h1 {
    color: #e2c5ff;
    font-size: 32px;
}

header p {
    color: #eadcff;
}

nav {
    background: #211438;
    padding: 12px;
    text-align: center;
    position: sticky;
    top: 0;
    z-index: 10;
}

nav a {
    color: #d9baff;
    text-decoration: none;
    margin: 8px;
    display: inline-block;
    font-size: 14px;
}

nav a:hover {
    color: white;
}

.container {
    width: 92%;
    max-width: 950px;
    margin: auto;
}

section {
    background: #211438;
    border: 1px solid #59377c;
    border-radius: 14px;
    padding: 22px;
    margin: 22px 0;
}

h2 {
    color: #d4aaff;
    border-bottom: 1px solid #7042a8;
    padding-bottom: 8px;
}

h3 {
    color: #c99cff;
}

input, textarea {
    width: 100%;
    padding: 13px;
    margin: 8px 0 15px;
    background: #140d22;
    border: 1px solid #8055b5;
    border-radius: 8px;
    color: white;
    font-size: 16px;
}

textarea {
    min-height: 90px;
}

button {
    padding: 12px 17px;
    margin: 5px 3px;
    border: none;
    border-radius: 8px;
    background: #8747d6;
    color: white;
    cursor: pointer;
    font-weight: bold;
}

button:hover {
    background: #a66be9;
}

.output {
    background: #140d22;
    border: 1px solid #8055b5;
    padding: 15px;
    border-radius: 8px;
    white-space: pre-wrap;
    overflow-wrap: anywhere;
    min-height: 45px;
}

.alphabet {
    text-align: center;
    padding: 15px;
    background: #140d22;
    border-radius: 8px;
    color: #d6b7ff;
    font-weight: bold;
    overflow-wrap: anywhere;
}

.member {
    background: #160d26;
    border: 1px solid #68418f;
    border-radius: 9px;
    padding: 12px;
    margin: 10px 0;
}

.member strong {
    color: #d7b5ff;
}

table {
    width: 100%;
    border-collapse: collapse;
    margin: 12px 0;
}

td, th {
    border: 1px solid #68418f;
    padding: 10px;
    text-align: left;
}

th {
    background: #382052;
    color: #e1c8ff;
}

footer {
    text-align: center;
    padding: 25px;
    color: #c6a7e5;
    background: #211438;
    margin-top: 30px;
}

.small {
    color: #cbb9df;
    font-size: 14px;
}

</style>
</head>

<body>

<header>
<h1>🔐 CAESAR CIPHER</h1>
<h2>Information Security Project</h2>
<p>Encryption, Decryption, Cryptanalysis and Security Analysis</p>
<p><strong>DEVELOPED BY RAFIULLAH</strong></p>
</header>

<nav>
<a href="#team">Team</a>
<a href="#intro">Introduction</a>
<a href="#algorithm">Algorithm</a>
<a href="#tool">Cipher Tool</a>
<a href="#attacks">Attacks</a>
<a href="#security">Security</a>
<a href="#applications">Applications</a>
<a href="#conclusion">Conclusion</a>
</nav>

<div class="container">

<!-- TEAM -->

<section id="team">
<h2>1. Project Team Members</h2>

<div class="member">
<strong>1. Rafiullah</strong><br>
Registration No: 25011598-155
</div>

<div class="member">
<strong>2. Ali Abdurahman</strong><br>
Registration No: 25011598-089
</div>

<div class="member">
<strong>3. Muhammad Awais</strong><br>
Registration No: 25011598-129
</div>

<div class="member">
<strong>4. Zeeshan Haider</strong><br>
Registration No: 25011598-065
</div>

<p><strong>Project Developer:</strong> Rafiullah</p>
</section>

<!-- INTRODUCTION -->

<section id="intro">
<h2>2. Introduction</h2>

<p>
The Caesar Cipher is one of the oldest and simplest encryption
techniques. It is a substitution cipher in which every letter
of the plaintext is shifted by a fixed number of positions
in the alphabet.
</p>

<p>
It is named after Julius Caesar, who historically used
a letter-shifting technique to protect messages.
</p>

<h3>What is Encryption?</h3>
<p>
Encryption converts readable information (plaintext)
into an unreadable form (ciphertext) to protect its meaning.
</p>

<h3>What is Decryption?</h3>
<p>
Decryption converts ciphertext back into its original
readable plaintext using the correct key.
</p>

<h3>Important Terms</h3>
<ul>
<li><strong>Plaintext:</strong> Original readable message.</li>
<li><strong>Ciphertext:</strong> Encrypted message.</li>
<li><strong>Key:</strong> Number of positions to shift letters.</li>
<li><strong>Encryption:</strong> Process of converting plaintext to ciphertext.</li>
<li><strong>Decryption:</strong> Process of recovering plaintext.</li>
</ul>
</section>

<!-- ALGORITHM -->

<section id="algorithm">
<h2>3. Working Algorithm</h2>

<p>The Caesar Cipher uses the following mathematical formulas:</p>

<p><strong>Encryption:</strong> E(x) = (x + k) mod 26</p>
<p><strong>Decryption:</strong> D(x) = (x - k + 26) mod 26</p>

<p>Where:</p>
<ul>
<li>x = Numerical position of a letter (A=0 to Z=25)</li>
<li>k = Secret key (0 to 25)</li>
<li>mod 26 = Keeps the result within the alphabet.</li>
</ul>

<h3>Alphabet Mapping</h3>

<div class="alphabet">
ABCDEFGHIJKLMNOPQRSTUVWXYZ
<br>
01234567890123456789012345
</div>

<h3>Example</h3>

<table>
<tr><th>Plaintext</th><td>HELLO</td></tr>
<tr><th>Key</th><td>3</td></tr>
<tr><th>Ciphertext</th><td>KHOOR</td></tr>
</table>

<p>
Each letter moves three positions forward:
H → K, E → H, L → O, L → O, O → R.
</p>
</section>

<!-- CIPHER TOOL -->

<section id="tool">
<h2>4. Live Caesar Cipher Tool</h2>

<p>Enter a message and a key between 0 and 25.</p>

<label>Enter Plaintext or Ciphertext:</label>
<textarea id="message" placeholder="Enter your message here..."></textarea>

<label>Enter Key:</label>
<input type="number" id="key" min="0" max="25" value="3">

<button onclick="encrypt()">Encrypt</button>
<button onclick="decrypt()">Decrypt</button>
<button onclick="clearAll()">Clear</button>

<h3>Output</h3>
<div class="output" id="result">Your result will appear here.</div>

<button onclick="copyResult()">Copy Result</button>
</section>

<!-- BRUTE FORCE -->

<section id="attacks">
<h2>5. Security Attacks</h2>

<h3>A. Brute Force Attack</h3>

<p>
A brute-force attack tries every possible key until the
correct plaintext is found. Caesar Cipher has only 26
possible keys, so this attack is very easy.
</p>

<textarea id="attackText" placeholder="Enter encrypted message..."></textarea>
<button onclick="bruteForce()">Run Brute Force Attack</button>

<div class="output" id="bruteResult">Attack results will appear here.</div>

<h3>B. Frequency Analysis Attack</h3>

<p>
Frequency analysis studies how often letters appear in
ciphertext. In English, letters such as E, T, A and O
are commonly used. This can help an attacker guess
the original message.
</p>

<textarea id="frequencyText" placeholder="Enter ciphertext for frequency analysis..."></textarea>
<button onclick="frequencyAnalysis()">Analyze Frequency</button>

<div class="output" id="frequencyResult">Frequency results will appear here.</div>

<h3>C. Known-Plaintext Attack</h3>

<p>
In a known-plaintext attack, an attacker knows a part of
the original message and its corresponding encrypted
message. By comparing the letters, the attacker can
discover the shift key and decrypt other messages.
</p>

<p><strong>Example:</strong></p>
<p>Known plaintext: HELLO</p>
<p>Ciphertext: KHOOR</p>
<p>Difference between H and K = 3, so the key is 3.</p>
</section>

<!-- LIMITATIONS -->

<section id="security">
<h2>6. Limitations of Caesar Cipher</h2>

<ul>
<li>Only 26 possible keys are available.</li>
<li>It is vulnerable to brute-force attacks.</li>
<li>Frequency analysis can reveal the original message.</li>
<li>It does not provide modern security.</li>
<li>It preserves letter patterns and repeated characters.</li>
<li>It should not be used to protect passwords or sensitive data.</li>
</ul>

<h3>Countermeasures</h3>

<ul>
<li>Use modern encryption algorithms such as AES for real security.</li>
<li>Use strong, randomly generated cryptographic keys.</li>
<li>Use secure communication protocols.</li>
<li>Do not rely on Caesar Cipher for confidential information.</li>
</ul>

<h3>Security Evaluation</h3>

<table>
<tr><th>Security Factor</th><th>Evaluation</th></tr>
<tr><td>Key Space</td><td>Very small (26 keys)</td></tr>
<tr><td>Brute Force Resistance</td><td>Very weak</td></tr>
<tr><td>Frequency Analysis Resistance</td><td>Very weak</td></tr>
<tr><td>Modern Security</td><td>Not secure</td></tr>
</table>
</section>

<!-- APPLICATIONS -->

<section id="applications">
<h2>7. Real-Life Applications</h2>

<ul>
<li>Teaching basic cryptography concepts.</li>
<li>Demonstrating substitution encryption.</li>
<li>Simple educational puzzles and games.</li>
<li>Historical study of secret communication.</li>
<li>Learning how encryption and decryption work.</li>
</ul>

<p>
The Caesar Cipher is mainly useful for education and
demonstration. It is not suitable for protecting
modern digital information.
</p>
</section>

<!-- CONCLUSION -->

<section id="conclusion">
<h2>8. Conclusion</h2>

<p>
The Caesar Cipher demonstrates the basic principles of
cryptography through letter substitution. It is simple
to understand and implement, but its small key space
makes it vulnerable to several attacks.
</p>

<p>
Through this project, we learned about encryption,
decryption, brute-force attacks, frequency analysis,
known-plaintext attacks and the importance of modern
security techniques.
</p>

<h3>Project Learning Outcomes</h3>
<ul>
<li>Understanding basic encryption and decryption.</li>
<li>Implementing a cipher using JavaScript.</li>
<li>Understanding common cryptographic attacks.</li>
<li>Learning the importance of secure encryption.</li>
</ul>
</section>

</div>

<footer>
<p>INFORMATION SECURITY PROJECT</p>
<p>CAESAR CIPHER</p>
<p>DEVELOPED BY RAFIULLAH</p>
<p>© 2026 Educational Project</p>
</footer>

<script>

function caesarCipher(text, key, direction) {

    let result = "";

    for (let i = 0; i < text.length; i++) {

        let code = text.charCodeAt(i);
        let newCode = code;

        if (code >= 65 && code <= 90) {
            newCode = 65 + ((code - 65 + direction * key + 26) % 26);
        }

        else if (code >= 97 && code <= 122) {
            newCode = 97 + ((code - 97 + direction * key + 26) % 26);
        }

        result += String.fromCharCode(newCode);
    }

    return result;
}

function getKey() {

    let key = Number(document.getElementById("key").value);

    if (!Number.isInteger(key) || key < 0 || key > 25) {
        alert("Enter a valid key between 0 and 25.");
        return null;
    }

    return key;
}

function encrypt() {

    let text = document.getElementById("message").value;
    let key = getKey();

    if (key === null) return;

    document.getElementById("result").textContent =
        caesarCipher(text, key, 1);
}

function decrypt() {

    let text = document.getElementById("message").value;
    let key = getKey();

    if (key === null) return;

    document.getElementById("result").textContent =
        caesarCipher(text, key, -1);
}

function clearAll() {

    document.getElementById("message").value = "";
    document.getElementById("key").value = 3;
    document.getElementById("result").textContent =
        "Your result will appear here.";

    document.getElementById("attackText").value = "";
    document.getElementById("bruteResult").textContent =
        "Attack results will appear here.";

    document.getElementById("frequencyText").value = "";
    document.getElementById("frequencyResult").textContent =
        "Frequency results will appear here.";
}

function copyResult() {

    let text = document.getElementById("result").textContent;

    if (!text || text === "Your result will appear here.") {
        alert("Nothing to copy.");
        return;
    }

    if (navigator.clipboard && window.isSecureContext) {
        navigator.clipboard.writeText(text)
            .then(() => alert("Copied successfully!"))
            .catch(() => alert("Please copy the result manually."));
    } else {
        alert("Clipboard unavailable. Please copy manually.");
    }
}

function bruteForce() {

    let text = document.getElementById("attackText").value;

    if (text.trim() === "") {
        alert("Enter ciphertext first.");
        return;
    }

    let output = "";

    for (let key = 0; key < 26; key++) {

        let decoded = caesarCipher(text, key, -1);

        output += "Key " + key + ": " + decoded + "\n\n";
    }

    document.getElementById("bruteResult").textContent = output;
}

function frequencyAnalysis() {

    let text = document.getElementById("frequencyText").value.toUpperCase();

    if (text.trim() === "") {
        alert("Enter ciphertext first.");
        return;
    }

    let counts = {};

    for (let i = 0; i < 26; i++) {
        counts[String.fromCharCode(65 + i)] = 0;
    }

    for (let char of text) {
        if (counts[char] !== undefined) {
            counts[char]++;
        }
    }

    let output = "LETTER FREQUENCY\n\n";

    for (let letter in counts) {
        output += letter + " : " + counts[letter] + "\n";
    }

    document.getElementById("frequencyResult").textContent = output;
}

</script>

</body>
</html>

