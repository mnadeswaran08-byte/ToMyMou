<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>For My Mudaser ❤️</title>
    <style>
        body {
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            margin: 0;
            background: linear-gradient(135deg, #ffafbd, #ffc3a0);
            font-family: 'Arial', sans-serif;
            text-align: center;
            overflow: hidden;
        }
        #card {
            background: white;
            padding: 30px;
            border-radius: 20px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
            width: 90%;
            max-width: 450px;
            min-height: 380px;
            display: flex;
            flex-direction: column;
            justify-content: center;
            position: relative;
        }
        h2 { color: #d63384; margin-bottom: 20px; }
        .btn-container {
            display: flex;
            justify-content: center;
            gap: 15px;
            margin-top: 10px;
            position: relative;
            min-height: 60px;
        }
        button {
            padding: 12px 25px;
            border: none;
            border-radius: 50px;
            cursor: pointer;
            font-weight: bold;
            transition: 0.3s;
            margin: 5px;
        }
        .next-btn { background-color: #ff4d6d; color: white; }
        .opt-btn { background-color: #f8bbd0; color: #d63384; border: 2px solid #ff4d6d; }
        .surprise-btn { 
            background-color: #ff4d6d; 
            color: white; 
            font-size: 1.1rem; 
            padding: 15px 30px;
        }
        .no-btn { 
            background-color: #dee2e6; 
            color: #495057; 
            position: absolute; 
            transition: 0.1s;
        }
        .hidden { display: none !important; } /* The !important makes sure it stays hidden */
        
        #valentinePhoto {
            width: 100%;
            max-width: 280px;
            border-radius: 15px;
            margin: 15px auto;
            border: 5px solid #ff4d6d;
            box-shadow: 0 5px 15px rgba(0,0,0,0.2);
            /* This ensures it starts hidden */
            display: none; 
            opacity: 0;
            transition: opacity 1s ease-in;
        }
        input {
            padding: 12px;
            border: 2px solid #ffafbd;
            border-radius: 10px;
            width: 80%;
            margin: 0 auto 20px auto;
            outline: none;
        }
    </style>
</head>
<body>

<div id="card">
    <div id="q0">
        <h2>Hiiii My Baby Jaan❤️...</h2>
        <p>I have a few important questions for you. Are you ready?</p>
        <button class="next-btn" onclick="nextStep(0)">Yes, let's go! →</button>
    </div>

    <div id="q1" class="hidden">
        <h2>What month was our very first date? 🗓️</h2>
        <div id="feedback" style="height: 30px; margin-bottom: 10px; font-weight: bold;"></div>
        <button class="opt-btn" onclick="checkMonth('july')">July</button>
        <button class="opt-btn" onclick="checkMonth('september')">September</button>
    </div>

    <div id="q2" class="hidden">
        <h2>What is one promise you'd like us to make to each other? (Take a pic of your answer)💍</h2>
        <input type="text" id="ans2" placeholder="Write it here Mr Shakespeare 🫴">
        <br>
        <button class="next-btn" onclick="nextStep(2)">Next →</button>
    </div>

    <div id="q3" class="hidden">
        <h2>Will I get my shower pic today? 🚿</h2>
        <p>(Answer carefully... 😉)</p>
        <div class="btn-container">
            <button class="next-btn" onclick="nextStep(3)">Yes!</button>
            <button id="no1" class="no-btn" onmouseover="dodge(this)">No</button>
        </div>
    </div>

    <div id="q4" class="hidden">
        <h2>Will you be my valentine baby? 🌹</h2>
        <div class="btn-container">
            <button class="next-btn" onclick="finish()">YES!</button>
            <button id="no2" class="no-btn" onmouseover="dodge(this)">No</button>
        </div>
    </div>

    <div id="final" class="hidden">
        <h2>YAY! I knew you'll choose the right answer! I love juuuuu my bodacious Valentine! ❤️😏</h2>
        <p>I saved your promise: <br><strong id="savedPromise"></strong></p>
        
        <button class="surprise-btn" id="kissBtn" onclick="showPhoto()">Click for a surprise 💋💋💋</button>
        
        <img id="valentinePhoto" src="https://i.postimg.cc/CKP65M5B/IMG-1488.avif" alt="Surprise Photo">
    </div>
</div>

<script>
    function nextStep(current) {
        document.getElementById('q' + current).classList.add('hidden');
        document.getElementById('q' + (current + 1)).classList.remove('hidden');
    }

    function checkMonth(choice) {
        const feedback = document.getElementById('feedback');
        if (choice === 'july') {
            feedback.innerHTML = "✨YEEEE BOO✨";
            feedback.style.color = "green";
            setTimeout(() => { nextStep(1); }, 1500);
        } else {
            feedback.innerHTML = "The fuck is this answer 💩";
            feedback.style.color = "brown";
        }
    }

    function dodge(btn) {
        const x = Math.random() * 200 - 100; 
        const y = Math.random() * 200 - 100;
        btn.style.transform = `translate(${x}px, ${y}px)`;
    }

    function finish() {
        const promise = document.getElementById('ans2').value;
        document.getElementById('q4').classList.add('hidden');
        document.getElementById('final').classList.remove('hidden');
        document.getElementById('savedPromise').innerText = '"' + promise + '"';
        document.body.style.background = "#ff4d6d";
    }

    function showPhoto() {
        const img = document.getElementById('valentinePhoto');
        const btn = document.getElementById('kissBtn');
        
        // This makes the button disappear
        btn.style.display = 'none';
        
        // This makes the photo appear
        img.style.display = 'block';
        
        // Small delay to trigger the fade-in effect
        setTimeout(() => {
            img.style.opacity = '1';
        }, 10);
    }
</script>

</body>
</html>
