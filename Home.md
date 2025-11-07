
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width,initial-scale=1.0,maximum-scale=1.0,user-scalable=no">
    <title>Product Purchase Form</title>
    <style>
/* ---------------------------------------------------- */
/* MOBILE OPTIMIZATION: Max-width set for smaller screens */
/* ---------------------------------------------------- */
body{font-family:sans-serif;background:#f4f7f6;display:flex;flex-direction:column;align-items:center;padding:10px; /* Reduced padding for mobile */
    min-height:100vh}

/* NEW: Class to hide elements when success message is shown */
.hide-on-success {
    display: none !important;
}

/* DP SECTION REMOVED/RESET */
.profile-img-container {
    padding: 0; 
    text-align: center;
    background: transparent; 
    border: none; 
    max-width: 400px;
    width: 100%;
}
.profile-img {
    display: none; 
}
/* END DP SECTION CHANGES */


/* ---------------------------------------------------- */
/* VERIFIED BADGE STYLE (Blue Circle, No White Border) */
/* ---------------------------------------------------- */
.verified-badge{
    color: white; /* White checkmark */
    background: linear-gradient(45deg, #1e90ff, #00bfff); /* Blue gradient for premium look */
    border-radius: 50%;
    padding: 2px; 
    font-size: 0.9em; 
    margin-left: 6px; 
    font-weight: 900;
    border: none; 
    box-shadow: 0 0 5px rgba(0, 191, 255, 0.5); /* Subtle glow maintained */
    line-height: 1;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    width: 20px; 
    height: 20px; 
    transform: translateY(-2px); 
}
/* ---------------------------------------------------- */


.brand-header{
    background:#fff;
    padding: 15px 20px 20px 20px; 
    border-radius:8px 8px 8px 8px; 
    margin-bottom:5px; 
    box-shadow:0 2px 10px rgba(0,0,0,.1);
    text-align:center;
    max-width:400px; 
    width:100%;
    border:1px solid #e0e0e0;
}
/* Name Heading Style - bold and professional */
.brand-header h1{
    margin:0;
    font-size:2.2em; /* Slightly larger heading */
    font-weight: 800; /* Extra bold */
    color: #333;
    letter-spacing: -0.5px;
}
/* Trust Line below header */
.trust-line {
    max-width:400px;
    width:100%;
    text-align:center;
    background: #e9f7ff; /* Light blue background */
    color: #007bff;
    padding: 8px 15px;
    border-radius: 8px;
    margin-bottom: 20px;
    font-size: 0.9em;
    font-weight: 600;
    border: 1px solid #007bff;
    /* Added flex for better icon alignment */
    display: flex;
    justify-content: space-around; 
    align-items: center;
}
.trust-line span {
    display: flex;
    align-items: center;
    gap: 5px;
}
.trust-line .icon {
    font-size: 1.2em;
}


/* SOCIAL MEDIA SERVICE HEADER STYLE */
.social-media-service-header {
    max-width:400px;
    width:100%;
    text-align:center;
    background: linear-gradient(90deg, #1e90ff, #00bfff); 
    color: white;
    padding: 10px 15px; 
    margin-bottom: -1px; 
    border-radius: 8px 8px 0 0; 
    font-weight: 800; 
    font-size: 1.15em; 
    box-shadow: 0 4px 6px rgba(0, 0, 0, 0.2); 
    letter-spacing: 0.5px;
    border: 1px solid #1e90ff;
}


#form-container{max-width:400px; 
    width:100%}

form{background:#fff;padding:20px; 
    border-radius:8px;box-shadow:0 2px 10px rgba(0,0,0,.1)}

/* ---------------------------------------------------- */
/* URGENT NOTICE BOARD STYLE */
/* ---------------------------------------------------- */
.notice-board{
    background:#ffebeb; /* Very Light Red/Pink Background */
    color:#333; 
    padding:15px; 
    border-radius:10px; 
    font-weight:600;
    margin-bottom:20px;
    border:3px solid #ff4d4d; /* Bright Red Border */
    box-shadow:0 4px 8px rgba(255,77,77,0.4); /* Stronger shadow */
    font-size:1em;
}
.notice-board h2 {
    font-size: 1.3em; 
    font-weight: 900; 
    color: #cc0000;
    margin-top: 0;
    border-bottom: 3px dashed #ff4d4d; /* Dashed line for urgency */
    padding-bottom: 8px;
    margin-bottom: 10px;
    text-align: center;
    display: flex; /* Centered with icon */
    align-items: center;
    justify-content: center;
    gap: 8px;
}
.notice-board ul{list-style-type:none;padding-left:0;margin:10px 0 0}
.notice-board ul li{margin-bottom:10px;position:relative;padding-left:30px;font-size:1em; line-height:1.5;} 
.notice-board ul li::before{content:'⚠️'; /* WARNING ICON */
    position:absolute;left:0;font-size:1.2em; color: #ff9900;} /* Orange color for warning */
.notice-board strong{color:#d63031; font-size: 1.1em;} 
.notice-board .highlight-blue{color:#1a73e8; font-weight:700;} 
/* ---------------------------------------------------- */


form h1{color:#333;text-align:center;margin-bottom:20px;border-bottom:2px solid #e0e0e0;padding-bottom:8px;font-size:1.5em}
fieldset{border:1px solid #dcdcdc;border-radius:5px;padding:15px; 
    margin-bottom:15px}
legend{font-size:1.1em;font-weight:700;color:#007bff;padding:0 8px}
label{display:block;margin-bottom:5px;font-weight:500;color:#555}

input:not(#upi_payment),select{width:100%;padding:8px; 
    margin-top:4px;border:1px solid #ccc;border-radius:4px;box-sizing:border-box}
#price_display{background:#f0f0f0;font-weight:700;color:#333}

/* UTR ID Specific Style to highlight it */
#utr_id {
    border: 2px solid #007bff; /* Blue Border */
    font-weight: 700;
    font-size: 1.1em;
    padding: 10px;
}

/* ---------------------------------------------------- */
/* NEW STYLES FOR SEPARATE PAYMENT METHODS */
/* ---------------------------------------------------- */

/* Container for separating QR and UPI ID */
.payment-method-box {
    padding: 15px;
    border-radius: 8px;
    margin-bottom: 15px;
    text-align: center;
    border: 1px solid #ddd;
}

/* QR Scanner Area Style */
.qr-scanner-area {
    background: #e9f7ff; /* Light blue background for scanner */
    border: 2px dashed #007bff; /* Dashed border to look distinct */
    margin-bottom: 0; /* No margin inside the payment-method-box */
    padding: 15px 10px;
}
.qr-scanner-area h3 {
    color: #007bff;
    margin-top: 0;
    font-size: 1.2em;
}
.qr-scanner-area img{width:120px;height:120px;border:1px solid #ccc;margin-bottom:8px}

/* Modern Green UPI ID Highlight Style (Same as previous step) */
.upi-id-highlight{
    background: #38c172; /* Vibrant Green background for payment focus */
    color: white; 
    padding: 18px 15px; 
    border: 1px solid #2d995b;
    border-radius: 12px; 
    font-weight: 700;
    margin: 0; /* No margin inside the payment-method-box */
    text-align: center;
    box-shadow: 0 6px 15px rgba(0, 0, 0, 0.2); 
    cursor: pointer; 
    position: relative; 
    transition: background 0.2s ease;
}
.upi-id-highlight:active{
    background: #2d995b; 
}
.upi-id-highlight p{
    margin: 0;
    font-size: 0.9em;
    color: #e6e6e6; 
    font-weight: 500;
}
.upi-id-highlight strong{
    font-size: 1.6em; 
    color: #fff; 
    display: block;
    margin-top: 8px;
    letter-spacing: 1.5px; 
}

/* Copy Confirmation Message Style */
#copy-confirm-message {
    position: fixed;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    background: #007bff; /* Blue for copy confirmation */
    color: white;
    padding: 15px 25px;
    border-radius: 8px;
    font-weight: 700;
    z-index: 1000;
    display: none; 
    opacity: 0;
    transition: opacity 0.3s ease-in-out;
    box-shadow: 0 5px 15px rgba(0,0,0,0.3);
}


.submit-btn-main{display:block;width:100%;padding:12px;margin-top:15px;background:#28a745;color:white;border:none;border-radius:6px;font-size:1em;font-weight:700;cursor:pointer}
.submit-btn-main:hover{background:#218838}
.notice-24hr{display:block;width:100%;padding:8px;margin-top:10px;background:#ffc107;color:#333;border:none;border-radius:4px;font-size:0.9em;font-weight:700;text-align:center;}

/* ---------------------------------------------------- */
/* ENHANCED SUCCESS MESSAGE STYLES (RASEED) - UPDATED FOR PREMIUM LOOK */
/* ---------------------------------------------------- */
#success-message{
    /* Premium background and border */
    background: #ffffff; 
    padding:25px; 
    border-radius:15px; 
    box-shadow:0 8px 30px rgba(0, 0, 0, 0.25); 
    text-align:center;
    /* Updated Border: Subtle gradient for a premium edge */
    border: 5px solid transparent; 
    background-image: linear-gradient(white, white), linear-gradient(45deg, #007bff, #00bcd4);
    background-origin: border-box;
    background-clip: padding-box, border-box;
    /* End Updated Border */
    max-width:350px; /* **CHANGED: Reduced max-width for smaller receipt** */
    width:100%;
    display:none;
    margin-top:20px;
    animation: fadeIn 0.5s ease-out; 
}
@keyframes fadeIn {
    from { opacity: 0; transform: translateY(20px); }
    to { opacity: 1; transform: translateY(0); }
}

#success-message h2{
    color:#007bff;
    margin-top:0;
    font-size:1.6em; /* **CHANGED: Smaller heading font size** */
    font-weight: 900;
    border-bottom: 3px solid #e0e0e0; 
    padding-bottom: 10px; /* Reduced padding */
    margin-bottom: 12px; /* Reduced margin */
}
.order-summary {
    text-align: left;
    margin: 10px auto; /* Reduced margin */
    padding: 0; 
    border: none;
    border-radius: 12px; 
    background: #fcfcfc; 
    box-shadow: 0 1px 5px rgba(0,0,0,0.1);
    overflow: hidden; 
}

/* FINAL TABLE STYLES FOR RECEIPT (Clean, Borderless Look) */
.summary-table {
    width: 100%;
    border-collapse: collapse;
    border: none; 
}

.summary-table th, .summary-table td {
    padding: 10px 12px; /* **CHANGED: Reduced padding for cells** */
    /* Updated: Solid, faint line for a more formal look */
    border-bottom: 1px solid #e0e0e0; 
    font-size: 0.9em; /* **CHANGED: Smaller default font size for table** */
}

.summary-table th {
    /* TH is now the Label/Description, should be left-aligned and professional */
    background-color: transparent; 
    color: #555; /* Neutral dark gray for labels */
    font-weight: 600; 
    text-align: left; /* Aligns description to the left */
    width: 45%; /* Give enough space for the label */
}
/* ----- रसीद की वैल्यू (डेटा) के लिए स्टाइल ----- */
.summary-table td {
    /* TD is now the Value/Data, should be right-aligned and prominent */
    font-weight: 700; 
    color: #333333; /* हल्का काला (Deep Gray) */
    text-align: right; /* Aligns data to the right */
    width: 55%; /* Give value enough space */
}

/* ------------------------------------------- */
/* ***** KEY HIGHLIGHTS FOR RECEIPT ***** */
/* ------------------------------------------- */

/* 1. Paid Amount (Financial Highlight) - NOW BLACK (Covered by default td color) */
.summary-table .highlight-green td {
    color: #000000; /* Deep Black/Default color */
    font-size: 1.2em; /* **CHANGED: Smaller font size for paid amount** */
    font-weight: 900; 
    /* Remove bottom border from this row for a clean final look before UTR */
    border-bottom: none; 
}

/* 2. UTR ID (Confirmation ID) - Prominent but Neutral */
.summary-table .highlight-utr th,
.summary-table .highlight-utr td {
    border-top: 1px solid #e0e0e0;
    border-bottom: 3px double #333; /* Double line to separate final payment info */
}
.summary-table .highlight-utr td {
    color: #333333; /* Neutral black/gray */
    font-weight: 900;
    font-size: 1.0em; /* **CHANGED: Slightly smaller font size for UTR** */
    background: #f0f0f0; /* Slight gray background for UTR value */
}

/* 3. Order Time (Subtle but Clear) - Smaller, lighter text */
.summary-table .highlight-time th,
.summary-table .highlight-time td {
    font-size: 0.8em; /* **CHANGED: Even smaller font size for order time** */
    color: #888;
    border-bottom: none;
    padding-bottom: 8px; /* Reduced padding */
    padding-top: 8px; /* Reduced padding */
}
.summary-table .highlight-time td {
    font-weight: 600;
}
/* ------------------------------------------- */

/* Receipt Header (नीला बैकग्राउंड, सफ़ेद टेक्स्ट) */
.receipt-header {
    background: #007bff; /* नीला */
    color: white; /* सफ़ेद */
    padding: 12px 15px; /* Reduced padding */
    border-radius: 12px 12px 0 0; 
    font-weight: 800; 
    display: flex;
    justify-content: space-between;
    align-items: center;
    font-size: 0.95em; /* Reduced font size */
    margin-bottom: 0;
}
.receipt-header span:first-child {
    font-size: 1em; /* Reduced font size */
    font-weight: 900;
}
.receipt-header span:last-child {
    color: white; /* सफ़ेद */
    font-weight: 900;
    background: transparent;
    padding: 0;
}


.summary-table tr:last-child td, .summary-table tr:last-child th {
    border-bottom: none;
}


.back-btn{display:block;width:100%;padding:10px;margin-top:15px;background:#007bff;color:white;border:none;border-radius:6px;font-size:0.9em;font-weight:700;cursor:pointer}
.back-btn:hover{background:#0056b3}

/* --- UPI APP BUTTONS STYLES --- */
.upi-app-button {
    display: block;
    text-align: center;
    padding: 15px 10px;
    margin: 10px 0;
    border-radius: 8px;
    color: white;
    text-decoration: none;
    font-weight: 700;
    font-size: 1em;
    box-shadow: 0 4px 6px rgba(0, 0, 0, 0.15);
    transition: transform 0.1s;
}
.upi-app-button:active {
    transform: translateY(2px);
    box-shadow: 0 2px 4px rgba(0, 0, 0, 0.15);
}

/* Specific Colors */
.phonepe-btn {
    background-color: #673ab7; /* PhonePe Violet */
}
.google-pay-btn {
    background-color: #4285F4; /* Google Pay Blue */
    background: linear-gradient(90deg, #4285F4, #00C853); /* Blue to Green gradient for Google Pay */
}
.paytm-btn {
    background-color: #00B9F1; /* Paytm Blue */
}

/* Required Note Style */
.required-note {
    background-color: #ffe5e5; /* Light Red/Pink background */
    color: #cc0000; /* Dark Red text */
    padding: 10px;
    border: 1px solid #ff9999;
    border-radius: 6px;
    font-weight: 600;
    margin-top: 15px;
    text-align: center;
}

/* --- NEW STYLES FOR COLLAPSIBLE PAYMENT SECTION (Accordion) --- */
.collapsible-header {
    background: #007bff; /* Blue header for the collapsible section */
    color: white;
    padding: 12px 15px;
    border-radius: 6px;
    margin-top: 15px;
    margin-bottom: 0;
    font-size: 1.1em;
    font-weight: 700;
    cursor: pointer; /* Indicates it's clickable */
    user-select: none; /* Prevent text selection */
    transition: background 0.3s ease;
    border: 1px solid #0056b3;
    display: flex;
    justify-content: space-between;
    align-items: center;
}
.collapsible-header:hover {
    background: #0056b3;
}
.collapsible-content {
    max-height: 0; /* Initially hidden */
    overflow: hidden;
    transition: max-height 0.3s ease-out, padding 0.3s ease-out;
    padding: 0 15px; /* No padding when collapsed */
    background: #f8f9fa; /* Light background for content */
    border-radius: 0 0 8px 8px;
    border: 1px solid #ddd;
    border-top: none;
}
.collapsible-content.active {
    max-height: 500px; /* Sufficient height to show content */
    padding: 15px; /* Add padding when active */
}
/* Arrow icon for the header */
.collapsible-header::after {
    content: '▶'; /* Right-pointing triangle */
    font-size: 1em;
    transition: transform 0.3s ease;
}
.collapsible-header.active::after {
    content: '▼'; /* Down-pointing triangle when active */
    transform: rotate(0deg); /* No rotation needed if using a down arrow */
}

/* Additional utility class for success message confirmation line */
.notice-24hr.success-conf {
    background: #28a745;
    color: white;
    margin-top: 15px;
    cursor: default;
    border-radius: 6px;
    padding: 10px 15px;
    font-size: 1em;
    font-weight: 800;
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 10px;
}
</style>
</head>
<body>

<div id="copy-confirm-message">
    ✅ UPI ID Copied! (कॉपी हो गई)
</div>

<div id="main-content-wrapper">

    <div class="social-media-service-header">
        🌟 All Social Media Services Available 🚀
    </div>

    <div class="profile-img-container">
        </div>
    <div class="brand-header">
        <h1>Niraj Yadav<span class="verified-badge" title="Official Verified Account">✓</span></h1>
    </div>

    <div class="trust-line">
        <span><span class="icon">🔒</span> **100% Secure** Payments</span>
        <span><span class="icon">⚡**Fast** Delivery</span>
        <span><span class="icon">🛡️**Guaranteed** Service</span>
    </div>

    <div class="notice-board">
        <h2>🚨 **बहुत ज़रूरी सूचना!** 🚨</h2>
        <ul>
            <li><span class="highlight-blue">**100% Original**</span> सभी सोशल मीडिया सेवाएँ **गारंटी** के साथ उपलब्ध हैं।</li>
            <li>**❌ सबसे बड़ी चेतावनी:** एक ही लिंक पर **दो बार ऑर्डर न करें!** पहले ऑर्डर के पूरा होने का इंतज़ार करें। **डबल ऑर्डर विफल हो जाएँगे और रिफंड नहीं मिलेगा, यह आपकी ज़िम्मेदारी है।**</li>
            <li>**📌 Instagram Followers के लिए:** बेहतर रिफिल सपोर्ट के लिए अपने अकाउंट की **"Flag for review" सेटिंग को OFF** रखें।</li>
            <li>किसी भाई का **Instagram खराब हो गया है?** तुरंत ठीक कराएँ <strong style="color:#d63031;">मात्र ₹200</strong> में। (Fix your disabled/bugged account)</li>
        </ul>
    </div>

    <div id="form-container">
        <form id="order-form">
            <h1>Product Order Form 🛍️</h1>
            
            <fieldset>
                <legend>📦 Product Selection</legend>
                <p><label for="product">Select Product:</label>
                    <select id="product" name="selected_product" required>
                        <option value="">-- Choose Product/Service --</option>
                        <option value="Instagram Followers">Instagram Followers</option><option value="Instagram Likes">Instagram Likes</option>
                        <option value="Instagram Views">Instagram Views</option><option value="Instagram Comments">Instagram Comments</option>
                        <option value="Facebook Followers">Facebook Followers</option><option value="Facebook Likes">Facebook Likes</option>
                        <option value="Facebook Views">Facebook Views</option><option value="Facebook Comments">Facebook Comments</option>
                        <option value="YouTube Subscribers">YouTube Subscribers</option><option value="YouTube Likes">YouTube Likes</option>
                        <option value="YouTube Views">YouTube Views</option><option value="YouTube Comments">YouTube Comments</option>
                        <option value="Instagram Repair">Instagram Account Repair (₹200 Fixed)</option>
                    </select></p>
                
                <p><label for="quantity">Quantity:</label>
                    <select id="quantity" name="quantity" required>
                        <option value="">-- Select Quantity --</option>
                        <option value="100">100</option><option value="200">200</option><option value="500">500</option>
                        <option value="1000">1K</option><option value="2000">2K</option>
                        <option value="5000">5K</option><option value="10000">10K</option><option value="50000">50K</option>
                        <option value="100000">100K</option>
                    </select></p>
                    
                <p><label for="price_display">Total Price (₹):</label>
                    <input type="text" id="price_display" name="total_price_display" value="Select product and quantity" readonly></p>
            </fieldset>
            
            <fieldset>
                <legend>👤 Customer Details</legend>
                <p><label for="name">Full Name:</label><input type="text" id="name" name="full_name" required></p>
                <p><label for="link">Link/ID:</label><input type="text" id="link" name="user_link" placeholder="@username or Video/Photo/Channel Link/Issue" required></p>
            </fieldset>

            <fieldset>
                <legend>💰 Payment Details (Prepaid)</legend>
                
                <div class="payment-method-box qr-scanner-area">
                    <h3>1️⃣ QR Code Scan करें</h3>
                    <p>Payment करने के लिए **QR Code** को स्कैन करें:</p>
                    <img src="placeholder_qr.png" alt="UPI QR Code Scanner">
                </div>

                <div class="payment-method-box">
                    <h3>2️⃣ UPI ID इस्तेमाल करें</h3>
                    <div class="upi-id-highlight" id="upi-id-box" onclick="copyUPI()">
                        <p>या UPI ID इस्तेमाल करें (**कॉपी करने के लिए टैप करें**):</p>
                        <strong id="upi-id-text">niraj31@ptaxis</strong>
                    </div>
                </div>
                
                <div class="collapsible-payment-container">
                    <h3 class="collapsible-header">3️⃣ UPI Apps से सीधे Payment करें (Tap to Open)</h3>
                    <div class="collapsible-content" id="upi-apps-content">
                        <p style="margin-bottom: 15px; font-weight: 500;">अपनी पसंद का App चुनें और तुरंत भुगतान करें:</p>

                        <a href="upi://pay?pa=niraj31@ptaxis&pn=Niraj%20Yadav&cu=INR&am=1" class="upi-app-button phonepe-btn">
                            📱 **PhonePe** से Payment करें
                        </a>

                        <a href="upi://pay?pa=niraj31@ptaxis&pn=Niraj%20Yadav&cu=INR&am=1" class="upi-app-button google-pay-btn">
                            💳 **Google Pay** से Payment करें
                        </a>

                        <a href="upi://pay?pa=niraj31@ptaxis&pn=Niraj%20Yadav&cu=INR&am=1" class="upi-app-button paytm-btn">
                            💰 **Paytm** से Payment करें
                        </a>
                    </div>
                </div>
                <div class="required-note">
                    🔑 **ज़रूरी:** पेमेंट के बाद **UTR/Transaction ID** नीचे डालना अनिवार्य है!
                </div>
                
                <p style="margin-top:20px; text-align:center;">
                    <input type="radio" id="upi_payment" name="payment_method" value="UPI" checked required style="display:none;">
                    <label for="upi_payment" style="color:#28a745; font-weight:700; margin-bottom:10px; font-size:1.1em;">
                        ✅ Payment करने के बाद **नीचे डिटेल्स भरें**
                    </label>
                </p>
                
                <p><label for="paid_amount">Paid Amount (₹):</label>
                    <input type="number" id="paid_amount" name="paid_amount" min="1" placeholder="₹ Amount paid (Should match Total Price)" required></p>
                <p>
                    <label for="utr_id">UTR / Transaction ID:</label>
                    <input type="text" id="utr_id" name="utr_transaction_id" placeholder="Payment के बाद 12-digit UTR ID डालें" required>
                </p>
            </fieldset>
            
            <button type="submit" class="submit-btn-main">**ORDER SUBMIT करें**</button>
            
            <div class="notice-24hr">**(धैर्य बनाए रखें 24 घंटे के अंदर में ऑर्डर कंप्लीट हो जाएगा)**</div>
        </form>
    </div>

</div> 
<div id="success-message">
    <h2>🎉 **ऑर्डर सफलतापूर्वक लग गया है!**</h2>
    <p>आपका ऑर्डर स्वीकार कर लिया गया है। यह आपकी **रसीद (Receipt)** है।</p>
    
    <div class="order-summary">
        <div class="receipt-header">
            <span>🧾 **Transaction Receipt**</span>
            <span id="receipt-id-display">ID: #000000</span>
        </div>
        <div id="order-details-summary">
            </div>
    </div>
    
    <div class="notice-24hr success-conf">
        ✅ **पुष्टि:** आपका ऑर्डर 24 घंटे के अंदर पूरा हो जाएगा।
    </div>
    
    <button type="button" class="back-btn" onclick="goBackToForm()">**⬅️ नया ऑर्डर दें / वापस जाएँ**</button>
</div>


<script>
    const P=document.getElementById('product'),Q=document.getElementById('quantity'),D=document.getElementById('price_display'),L=document.getElementById('link'),M=200, PAID_AMT=document.getElementById('paid_amount');
    const orderForm = document.getElementById('order-form');
    const successMessage = document.getElementById('success-message');
    const upiIdText = document.getElementById('upi-id-text');
    const copyConfirmMessage = document.getElementById('copy-confirm-message');
    
    // NEW ELEMENT: Wrapper for all content except success message
    const mainContentWrapper = document.getElementById('main-content-wrapper');

    
    // Function to Copy UPI ID
    window.copyUPI = async function() {
        const upiId = upiIdText.innerText;
        try {
            await navigator.clipboard.writeText(upiId);
            copyConfirmMessage.style.display = 'block';
            setTimeout(() => { copyConfirmMessage.style.opacity = '1'; }, 10);
            setTimeout(() => {
                copyConfirmMessage.style.opacity = '0';
                setTimeout(() => { copyConfirmMessage.style.display = 'none'; }, 300);
            }, 1500); 
        } catch (err) {
            console.error('Failed to copy text: ', err);
            alert(`Copy failed. Please manually copy the UPI ID: ${upiId}`);
        }
    }
    
    const prices={
        "Instagram Followers":{"100":50,"200":90,"500":220,"1000":300,"2000":550,"5000":1300,"10000":2500,"50000":12000,"100000":23000},
        "Instagram Likes":{"100":30,"200":50,"500":120,"1000":150,"2000":280,"5000":650,"10000":1200,"50000":5500,"100000":10000},
        "Instagram Views":{"100":20,"200":35,"500":80,"1000":100,"2000":180,"5000":400,"10000":750,"50000":3500,"100000":6500},
        "Instagram Comments":{"100":90,"200":170,"500":400,"1000":450,"2000":850,"5000":2000,"10000":3800,"50000":18000,"100000":35000},
        "Facebook Followers":{"100":40,"200":75,"500":180,"1000":250,"2000":450,"5000":1100,"10000":2100,"50000":10000,"100000":19000},
        "Facebook Likes":{"100":35,"200":60,"500":140,"1000":180,"2000":320,"5000":750,"10000":1400,"50000":6500,"100000":12000},
        "Facebook Views":{"100":25,"200":45,"500":110,"1000":120,"2000":220,"5000":500,"10000":900,"50000":4200,"100000":8000},
        "Facebook Comments":{"100":80,"200":150,"500":360,"1000":400,"2000":750,"5000":1800,"10000":3400,"50000":16000,"100000":30000},
        "YouTube Subscribers":{"100":70,"200":130,"500":300,"1000":400,"2000":750,"5000":1800,"10000":3400,"50000":16500,"100000":32000},
        "YouTube Likes":{"100":40,"200":70,"500":160,"1000":200,"2000":380,"5000":900,"10000":1700,"50000":8000,"100000":15000},
        "YouTube Views":{"100":15,"200":30,"500":70,"1000":80,"2000":150,"5000":350,"10000":600,"50000":2800,"100000":5500},
        "YouTube Comments":{"100":100,"200":190,"500":460,"1000":500,"2000":950,"5000":2300,"10000":4400,"50000":21000,"100000":40000},
        "Instagram Repair":{"1000":200}
    };

    function u(){
        const p=P.value,q=Q.value;let f=0;
        
        if(p==="Instagram Repair"){
            L.placeholder="Kharab Instagram ID/Username aur samasya ka vivaran (Problem Description)";Q.disabled=true;Q.value="1000";f=200;
        }else{
            Q.disabled=false;
            L.placeholder=(p.includes("Followers")||p.includes("Subscribers"))?"Profile @Username or Channel Link":
                          (p.includes("Likes")||p.includes("Views")||p.includes("Comments"))?"Video/Photo Link (URL)":"@username or Video/Channel Link/Issue";
        }
        
        if(p&&q&&prices[p]&&prices[p][q]){
            f=prices[p][q];
        }
        
        D.value=f>0?`₹ ${f.toLocaleString('en-IN')}`:"Select product and quantity";
        PAID_AMT.value = f>0 ? f : ''; 
        PAID_AMT.setAttribute('min', f > 0 ? f : 1); 
        
        // --- UPI link update logic ---
        const amount = f > 0 ? f : 1; 
        const baseUpiUrl = `upi://pay?pa=niraj31@ptaxis&pn=Niraj%20Yadav&cu=INR&am=${amount}`;
        
        document.querySelectorAll('.upi-app-button').forEach(button => {
            button.href = baseUpiUrl;
        });
        // --- End UPI link update logic ---
    }

    P.addEventListener('change',u);
    Q.addEventListener('change',u);
    u();

    // Function to go back to the form and reset it
    window.goBackToForm = function() {
        successMessage.style.display = 'none';
        // Show the main content wrapper again
        mainContentWrapper.style.display = 'block'; // Block used for better visibility of elements
        orderForm.reset(); 
        u(); // Re-calculate prices and reset form display
        window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    // Submission Logic
    orderForm.addEventListener('submit', function(event) {
        event.preventDefault(); 

        // Add client-side validation check
        const calculatedPriceText = D.value.replace('₹ ', '').replace(/,/g, '');
        const calculatedPrice = parseFloat(calculatedPriceText) || 0;
        const paidAmount = parseFloat(PAID_AMT.value);

        if (calculatedPrice > 0 && paidAmount < calculatedPrice) {
            alert(`कृपया कम से कम Total Price (${D.value}) के बराबर राशि भरें।`);
            return;
        }

        // 1. Collect Data
        const productText = P.options[P.selectedIndex].text;
        const quantityText = Q.options[Q.selectedIndex].text;
        const utrId = document.getElementById('utr_id').value;
        const name = document.getElementById('name').value;
        const linkValue = L.value;

        
        const now = new Date();
        const dateString = now.toLocaleDateString('en-IN', {
            day: '2-digit',
            month: 'short',
            year: 'numeric',
            hour: '2-digit',
            minute: '2-digit'
        });
        
        // Generate a simple Order ID (6 digits based on timestamp for uniqueness)
        const orderId = 'NIR' + Math.floor(Math.random() * 900000 + 100000); 


        // 2. Format Order Summary HTML (Applying new highlight classes)
        const summaryHTML = `
            <table class="summary-table">
                <tr>
                    <th>Profile Name</th>
                    <td>${name}</td>
                </tr>
                <tr>
                    <th>Order Service</th>
                    <td>${productText}</td>
                </tr>
                <tr>
                    <th>Quantity</th>
                    <td>${quantityText}</td>
                </tr>
                <tr>
                    <th>Username/Link/ID</th> 
                    <td>${linkValue}</td>
                </tr>
                <tr class="highlight-green">
                    <th>Paid Amount</th>
                    <td>₹ ${paidAmount.toLocaleString('en-IN')}</td>
                </tr>
                <tr class="highlight-utr">
                    <th>UTR / Transaction ID</th>
                    <td>${utrId}</td>
                </tr>
                <tr class="highlight-time">
                    <th>Order Time</th>
                    <td>${dateString}</td>
                </tr>
            </table>
        `;
        
        // 3. Display Success Message and Hide Form
        document.getElementById('receipt-id-display').innerText = `ID: #${orderId}`;
        document.getElementById('order-details-summary').innerHTML = summaryHTML;
        
        mainContentWrapper.style.display = 'none';
        successMessage.style.display = 'block';

        window.scrollTo({ top: 0, behavior: 'smooth' });
    });

    // --- Accordion/Collapsible Logic for UPI Apps ---
    const collapsibleHeader = document.querySelector('.collapsible-header');
    const collapsibleContent = document.getElementById('upi-apps-content');

    collapsibleHeader.addEventListener('click', function() {
        this.classList.toggle('active');
        collapsibleContent.classList.toggle('active');
    });
    // --- End Accordion/Collapsible Logic ---

</script>

</body>
</html>
