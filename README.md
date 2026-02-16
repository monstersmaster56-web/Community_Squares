<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Community Squares</title>
<style>
body { font-family: Arial, sans-serif; background: #f9f9f9; margin: 20px; }
h1,h2 { text-align: center; }
#description { margin-bottom: 20px; text-align: center; }
#stats { margin-bottom: 20px; text-align: center; }
#grid { display: grid; grid-template-columns: repeat(auto-fill, 10px); gap: 1px; background: #000; justify-content: center; }
.square { width: 10px; height: 10px; background: #fff; display: flex; justify-content: center; align-items: center; overflow: hidden; }
.square img { width: 100%; height: 100%; object-fit: cover; }
#purchase-form { margin-top: 20px; text-align: center; }
input[type="number"], input[type="text"] { padding: 5px; margin: 5px; }
input[type="file"] { margin-top: 5px; }
button { padding: 8px 15px; margin-top: 10px; cursor: pointer; }
#qr { text-align: center; margin-top: 10px; }
</style>
</head>
<body>

<h1>Community Squares</h1>
<div id="description">
<p>This website is a symbolic platform where companies can advertise their social responsibility and show care for orphans. Each square represents a company's support for the community. Companies can claim multiple squares and display their logos to demonstrate their contribution.</p>
<p>Price per square: $1 (symbolic). USDT TRC20 Address: <b>TVueqx5b7jSui6fHwEsUewrKEc4bYcHVmw</b></p>
<div id="qr">
<img src="https://api.qrserver.com/v1/create-qr-code/?data=TVueqx5b7jSui6fHwEsUewrKEc4bYcHVmw&size=150x150" alt="USDT QR Code">
</div>
</div>

<div id="stats">
<p>Squares Remaining: <span id="squaresLeft">1000000</span></p>
<p>Total Companies Bought: <span id="totalBuyers">0</span></p>
<p>Top 3 Companies:</p>
<ol id="topCompanies">
<li>None</li>
<li>None</li>
<li>None</li>
</ol>
</div>

<div id="grid"></div>

<div id="purchase-form">
<h2>Claim Your Squares</h2>
<label>Company Name: <input type="text" id="companyName" placeholder="Your Company"></label><br>
<label>Number of Squares: <input type="number" id="numSquares" value="1" min="1" max="1000000"></label><br>
<label>Upload Logo: <input type="file" id="logoInput" accept="image/*"></label><br>
<button onclick="claimSquares()">Claim Squares</button>
</div>

<script>
// Config
const TOTAL_SQUARES = 1000000; // 1 million
let squaresLeft = TOTAL_SQUARES;
let companiesData = {};
let purchasedSquares = [];

// DOM
const squaresLeftEl = document.getElementById('squaresLeft');
const totalBuyersEl = document.getElementById('totalBuyers');
const topCompaniesEl = document.getElementById('topCompanies');
const gridContainer = document.getElementById('grid');

// Initialize grid
function createGrid() {
    for(let i=0;i<TOTAL_SQUARES;i++){
        const div = document.createElement('div');
        div.className='square';
        div.dataset.index=i;
        gridContainer.appendChild(div);
        purchasedSquares.push({company:null,img:null});
    }
}
createGrid();

// Update stats
function updateStats() {
    squaresLeftEl.textContent = squaresLeft.toLocaleString();
    totalBuyersEl.textContent = Object.keys(companiesData).length;
    let sorted = Object.entries(companiesData).sort((a,b)=>b[1]-a[1]);
    topCompaniesEl.innerHTML='';
    for(let i=0;i<3;i++){
        if(sorted[i]){
            let li = document.createElement('li');
            li.textContent = `${sorted[i][0]} - ${sorted[i][1]} squares`;
            topCompaniesEl.appendChild(li);
        } else {
            let li = document.createElement('li');
            li.textContent = 'None';
            topCompaniesEl.appendChild(li);
        }
    }
}

// Claim squares
function claimSquares() {
    const companyName = document.getElementById('companyName').value.trim();
    let num = parseInt(document.getElementById('numSquares').value);
    const logoInput = document.getElementById('logoInput');

    if(!companyName || num <=0 || squaresLeft <=0){
        alert('Enter a valid company name and number of squares.');
        return;
    }

    if(num > squaresLeft) num = squaresLeft;

    if(logoInput.files[0]){
        const reader = new FileReader();
        reader.onload = function(e){
            const logoSrc = e.target.result;
            let purchasedCount=0;
            for(let i=0;i<purchasedSquares.length && purchasedCount<num;i++){
                if(purchasedSquares[i].company===null){
                    purchasedSquares[i].company=companyName;
                    purchasedSquares[i].img=logoSrc;
                    const div = gridContainer.children[i];
                    const imgEl = document.createElement('img');
                    imgEl.src=logoSrc;
                    div.appendChild(imgEl);
                    purchasedCount++;
                }
            }
            if(companiesData[companyName]){
                companiesData[companyName]+=purchasedCount;
            } else {
                companiesData[companyName]=purchasedCount;
            }
            squaresLeft-=purchasedCount;
            updateStats();
            alert(`${purchasedCount} squares claimed successfully by ${companyName}!`);
        }
        reader.readAsDataURL(logoInput.files[0]);
    } else {
        alert('Please upload a logo.');
    }
}

updateStats();
</script>

</body>
</html>
