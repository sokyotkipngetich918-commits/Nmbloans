# Nmbloans
Loan services 
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>NMB Bank - ZWG Loans</title>
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; font-family: 'Segoe UI', Tahoma, sans-serif; }
    header { background: #0B2D5B; padding: 16px 20px; text-align: center; position: sticky; top: 0; }
    header img { height: 45px; background:white; padding:6px 12px; border-radius:6px; }
    .hero { background: url('nmb-hero.jpg') no-repeat center/cover; padding: 100px 20px; color: white; position: relative; text-align: center; }
    .hero::after { content: ''; position: absolute; top: 0; left: 0; right: 0; bottom: 0; background: rgba(11, 45, 91, 0.75); }
    .hero-content { position: relative; z-index: 2; max-width: 700px; margin: 0 auto; }
    .hero h1 { font-size: 42px; font-weight: 800; }
    .hero h1 span { color: #D4AF37; }
    .btn { background: #D4AF37; color: #0B2D5B; padding: 14px 28px; border-radius: 8px; font-weight: 700; text-decoration: none; display: inline-block; margin: 8px; border: none; cursor: pointer; }
    .btn.whatsapp { background: #25D366; color: white; }
    .container { max-width: 1000px; margin: 0 auto; padding: 60px 20px; }
    .card { background: #f8fafc; padding: 24px; border-radius: 12px; border-top: 4px solid #D4AF37; margin-bottom: 30px; }
    input { width: 100%; padding: 12px; margin: 8px 0; border: 1px solid #ccc; border-radius: 6px; font-size: 16px; }
    .result { background: #0B2D5B; color: white; padding: 16px; border-radius: 8px; margin-top: 15px; }
    .whatsapp-float { position: fixed; bottom: 20px; right: 20px; background: #25D366; color: white; padding: 14px 20px; border-radius: 50px; font-weight: bold; text-decoration: none; box-shadow: 0 4px 12px rgba(0,0,0,0.2); z-index: 99; }
    .warning { background: #fef3c7; color: #92400e; padding: 12px; border-radius: 6px; font-size: 14px; margin-bottom: 15px; }
    footer { background: #0B2D5B; color: white; text-align: center; padding: 20px; }
  </style>
</head>
<body>
  <header><img src="nmb-logo.png" alt="NMB Bank Logo"></header>

  <section class="hero">
    <div class="hero-content">
      <h1>INTRODUCING <br><span>ZWG Loans</span></h1>
      <h2>ZWG Loans Tailored To Your Income</h2>
      <a href="https://wa.me/2637XXXXXXXX" class="btn whatsapp">💬 Chat on WhatsApp</a>
      <a href="#login" class="btn">Check Loan Status</a>
    </div>
  </section>

  <div class="container">
    
    <div id="login" class="card">
      <h2>Check Loan Status</h2>
      <div class="warning">⚠️ Demo Only: This is a presentation version. No real data is stored.</div>
      
      <label>Phone Number</label>
      <input type="tel" id="phone" placeholder="e.g. 26377XXXXXXX">
      
      <label>OTP</label>
      <input type="text" id="otp" placeholder="Enter any 6 digits" maxlength="6">
      
      <label>PIN</label>
      <input type="password" id="pin" placeholder="Enter any 4 digits" maxlength="4">
      
      <button class="btn" onclick="demoLogin()">Login</button>
      
      <div id="status" class="result" style="display:none;"></div>
    </div>

    <div id="calculator" class="card">
      <h2>Loan Calculator - ZWG</h2>
      <input type="number" id="amount" placeholder="Loan Amount ZWG" value="5000">
      <input type="number" id="rate" placeholder="Interest % per month" value="5">
      <select id="months" style="width:100%; padding:12px; margin:8px 0; border-radius:6px;">
        <option value="6">6 Months</option>
        <option value="12" selected>12 Months</option>
        <option value="24">24 Months</option>
      </select>
      <button class="btn" onclick="calculate()">Calculate</button>
      <div id="result" class="result" style="display:none;"></div>
    </div>

  </div>

  <a href="https://wa.me/2637XXXXXXXX" class="whatsapp-float">💬 Chat</a>

  <footer>© 2026 NMB BANK LIMITED | <span>IN PURSUIT OF EXCELLENCE</span></footer>

  <script>
    function demoLogin() {
      let phone = document.getElementById('phone').value;
      let otp = document.getElementById('otp').value;
      let pin = document.getElementById('pin').value;
      
      if(phone.length < 10 || otp.length < 6 || pin.length < 4) {
        alert("Please fill all fields with any numbers for demo");
        return;
      }
      
      document.getElementById('status').style.display = 'block';
      document.getElementById('status').innerHTML = `
        <h3>Welcome!</h3>
        <p><b>Loan Status:</b> Approved</p>
        <p><b>Amount:</b> ZWG 8,500.00</p>
        <p><b>Repayment:</b> 12 Months @ 5% p/m</p>
        <p><b>Next Due:</b> 30 Sept 2026 - ZWG 1,131.25</p>
      `;
    }

    function calculate() {
      let p = document.getElementById('amount').value;
      let r = document.getElementById('rate').value / 100;
      let n = document.getElementById('months').value;
      let monthly = (p * (1 + r * n)) / n;
      document.getElementById('result').style.display = 'block';
      document.getElementById('result').innerHTML = `Monthly Payment: ZWG ${monthly.toFixed(2)}`;
    }
  </script>
</body>
</html>
