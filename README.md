<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover" />
  <meta name="description" content="RO Store - katalog produk dan pemesanan melalui WhatsApp." />
  <meta name="theme-color" content="#0c4f31" />
  <title>RO Store | Belanja Produk</title>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.2/jspdf.umd.min.js"></script>
  <style>
    :root {
      --green: #167447;
      --dark: #0c4f31;
      --mint: #eaf7ef;
      --lime: #b9e769;
      --ink: #183329;
      --muted: #687b71;
      --line: #e3ece6;
      --bg: #f7faf7;
      --shadow: 0 12px 32px rgba(18, 65, 42, 0.09);
    }
    {
      box-sizing: border-box;
    }
    html {
      scroll-behavior: smooth;
      scroll-padding-top: 90px;
    }
    body {
      margin: 0;
      font-family: Inter, system-ui, -apple-system, "Segoe UI", sans-serif;
      color: var(--ink);
      background: var(--bg);
      line-height: 1.5;
    }
    button,
    input,
    textarea,
    select {
      font: inherit;
    }

    button {
      cursor: pointer;
    }

    .topbar {
      background: var(--dark);
      color: #e9fff1;
      text-align: center;
      padding: 8px 12px;
      font-size: 12px;
    }

    header {
      position: sticky;
      top: 0;
      z-index: 20;
      background: rgba(255, 255, 255, 0.97);
      border-bottom: 1px solid var(--line);
    }

    .nav {
      max-width: 1160px;
      margin: auto;
      padding: 12px 20px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 14px;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 9px;
      color: var(--dark);
      text-decoration: none;
      font-weight: 900;
      font-size: 21px;
      letter-spacing: 0.5px;
    }

    .brand-mark {
      width: 36px;
      height: 36px;
      border-radius: 12px;
      display: grid;
      place-items: center;
      background: var(--lime);
    }

    .nav-links {
      display: flex;
      gap: 22px;
      align-items: center;
    }

    .nav-links a {
      color: var(--ink);
      text-decoration: none;
      font-size: 13px;
      font-weight: 700;
    }

    .cart-button,
    .add-btn,
    .submit {
      border: 0;
      background: var(--green);
      color: #fff;
      font-weight: 800;
    }

    .cart-button {
      border-radius: 999px;
      padding: 10px 15px;
      white-space: nowrap;
    }

    .hero {
      background:
        radial-gradient(circle at 85% 20%, rgba(185, 231, 105, 0.3), transparent 28%),
        linear-gradient(120deg, #0c4f31, #167447 65%, #2b8c5a);
      color: #fff;
    }

    .hero-inner {
      max-width: 1160px;
      margin: auto;
      padding: 56px 22px;
      display: grid;
      grid-template-columns: 1.15fr 0.85fr;
      align-items: center;
      gap: 32px;
    }

    .eyebrow {
      display: inline-block;
      padding: 6px 11px;
      border-radius: 99px;
      background: #ffffff20;
      color: #e9ffd2;
      font-size: 11px;
      font-weight: 850;
      letter-spacing: 1px;
    }

    h1 {
      font-size: clamp(34px, 5vw, 58px);
      line-height: 1.08;
      letter-spacing: -1.5px;
      margin: 15px 0;
    }

    .hero p {
      max-width: 580px;
      color: #e1f3e8;
      font-size: 15px;
      line-height: 1.75;
    }

    .hero-actions {
      display: flex;
      gap: 10px;
      flex-wrap: wrap;
      margin-top: 22px;
    }

    .btn {
      display: inline-flex;
      justify-content: center;
      align-items: center;
      padding: 12px 17px;
      border-radius: 11px;
      text-decoration: none;
      font-weight: 850;
      font-size: 13px;
    }

    .btn-primary {
      background: var(--lime);
      color: var(--dark);
    }

    .btn-light {
      background: #fff;
      color: var(--dark);
    }

    .hero-art {
      min-height: 220px;
      border: 1px solid #ffffff45;
      border-radius: 24px;
      background: #ffffff16;
      display: grid;
      place-items: center;
      text-align: center;
      padding: 24px;
    }

    .hero-art .leaf {
      font-size: 76px;
    }

    .hero-art strong {
      display: block;
      font-size: 21px;
      margin: 5px 0;
    }

    .hero-art span {
      font-size: 12px;
      color: #d9f1df;
    }

    .section {
      max-width: 1160px;
      margin: auto;
      padding: 52px 20px;
    }

    .section-head {
      display: flex;
      justify-content: space-between;
      align-items: end;
      gap: 18px;
      margin-bottom: 22px;
    }

    .section-kicker {
      color: var(--green);
      font-size: 11px;
      font-weight: 900;
      letter-spacing: 1.4px;
      text-transform: uppercase;
    }

    h2 {
      font-size: clamp(25px, 3vw, 34px);
      letter-spacing: -0.7px;
      margin: 5px 0 0;
    }

    .section-head p {
      margin: 0;
      color: var(--muted);
      font-size: 13px;
    }

    .products {
      display: grid;
      grid-template-columns: repeat(3, minmax(0, 1fr));
      gap: 18px;
    }

    .product {
      min-width: 0;
      background: #fff;
      border: 1px solid var(--line);
      border-radius: 18px;
      overflow: hidden;
      box-shadow: 0 5px 20px #14462d0a;
      display: flex;
      flex-direction: column;
    }

    .product-image {
      height: 190px;
      min-height: 190px;
      width: 100%;
      padding: 8px;
      display: grid;
      place-items: center;
      position: relative;
      background: linear-gradient(145deg, #eaf7ef, #f8fbea);
      overflow: hidden;
    }

    .product-image img {
      width: 100%;
      height: 100%;
      object-fit: contain;
      object-position: center;
      padding: 4px;
      display: block;
    }

    .placeholder {
      text-align: center;
      padding: 16px;
      color: var(--green);
    }

    .placeholder b {
      display: block;
      font-size: 55px;
      line-height: 1.2;
    }

    .placeholder span {
      font-size: 10px;
      font-weight: 900;
      letter-spacing: 1px;
    }

    .product-body {
      padding: 14px;
      display: flex;
      flex-direction: column;
      flex: 1;
    }

    .product-tag {
      align-self: flex-start;
      color: var(--green);
      background: var(--mint);
      border-radius: 99px;
      padding: 4px 8px;
      font-size: 10px;
      font-weight: 900;
      text-transform: uppercase;
    }

    .product h3 {
      font-size: 18px;
      line-height: 1.3;
      margin: 10px 0 6px;
    }

    .product-desc {
      color: var(--muted);
      font-size: 13px;
      line-height: 1.65;
      min-height: 0;
    }

    .product-bottom {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
      margin-top: 14px;
      flex-wrap: wrap;
    }

    .price {
      font-size: 17px;
      font-weight: 950;
      color: var(--dark);
    }

    .product-actions {
      display: flex;
      gap: 8px;
      flex-wrap: wrap;
    }

    .add-btn {
      border-radius: 9px;
      padding: 10px 12px;
      font-size: 12px;
    }

    .detail-btn {
      border: 1px solid #cfe2d5;
      background: #fff;
      color: var(--dark);
      border-radius: 9px;
      padding: 9px 11px;
      font-size: 12px;
      font-weight: 800;
    }

    .how {
      background: var(--mint);
    }

    .how-inner {
      max-width: 1160px;
      margin: auto;
      padding: 40px 20px;
      display: grid;
      grid-template-columns: repeat(3, minmax(0, 1fr));
      gap: 15px;
    }

    .step {
      background: #fff;
      border-radius: 16px;
      padding: 20px;
    }

    .step b {
      display: grid;
      place-items: center;
      width: 34px;
      height: 34px;
      border-radius: 10px;
      background: var(--lime);
      color: var(--dark);
    }

    .step h3 {
      margin: 12px 0 5px;
      font-size: 16px;
    }

    .step p {
      margin: 0;
      color: var(--muted);
      font-size: 13px;
      line-height: 1.6;
    }

    .checkout-layout {
      display: grid;
      grid-template-columns: 0.9fr 1.1fr;
      gap: 18px;
      align-items: start;
    }

    .panel {
      background: #fff;
      border: 1px solid var(--line);
      border-radius: 18px;
      padding: 21px;
      box-shadow: 0 5px 20px #14462d0a;
      min-width: 0;
    }

    .panel h3 {
      margin: 0 0 14px;
      font-size: 18px;
    }

    .empty {
      color: var(--muted);
      font-size: 13px;
      padding: 12px 0;
    }

    .cart-row {
      display: grid;
      grid-template-columns: minmax(0, 1fr) auto;
      gap: 10px;
      padding: 12px 0;
      border-bottom: 1px solid var(--line);
    }

    .cart-row strong {
      display: block;
      font-size: 13px;
    }

    .cart-row small {
      color: var(--muted);
      font-size: 11px;
    }

    .qty {
      display: flex;
      align-items: center;
      gap: 7px;
    }

    .qty button {
      width: 29px;
      height: 29px;
      border: 1px solid var(--line);
      border-radius: 8px;
      background: #fff;
      color: var(--green);
      font-weight: 900;
    }

    .remove {
      border: 0;
      background: transparent;
      color: #b34b4b;
      font-size: 11px;
      padding: 5px 0;
    }

    .total {
      display: flex;
      justify-content: space-between;
      gap: 10px;
      padding-top: 16px;
      margin-top: 7px;
      font-weight: 950;
      font-size: 16px;
    }

    .discount-box {
      margin-top: 16px;
      padding: 14px;
      border: 1px solid #dcebe0;
      border-radius: 12px;
      background: #f8fcf9;
    }

    .discount-box label {
      display: block;
      margin-bottom: 8px;
    }

    .discount-select {
      width: 100%;
      border: 1px solid #cfe2d5;
      border-radius: 9px;
      padding: 11px 12px;
      background: #fff;
      color: var(--ink);
      font-weight: 750;
    }

    .discount-row,
    .payable-row {
      display: flex;
      justify-content: space-between;
      gap: 10px;
      padding-top: 10px;
      font-size: 13px;
    }

    .discount-row {
      color: #b34b4b;
    }

    .payable-row {
      margin-top: 10px;
      padding-top: 13px;
      border-top: 1px dashed #cbded0;
      font-size: 17px;
      font-weight: 950;
      color: var(--dark);
    }

    .discount-hint {
      margin-top: 6px;
      color: var(--muted);
      font-size: 11px;
    }

    .form-grid {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 12px;
    }

    .field {
      display: flex;
      flex-direction: column;
      gap: 6px;
      min-width: 0;
    }

    .field.full {
      grid-column: 1 / -1;
    }

    label {
      font-size: 12px;
      font-weight: 800;
      color: #385548;
    }

    input,
    textarea {
      width: 100%;
      min-width: 0;
      border: 1px solid #dce8df;
      border-radius: 10px;
      padding: 11px 12px;
      color: var(--ink);
      background: #fcfefc;
    }

    input:focus,
    textarea:focus {
      outline: 2px solid #16744730;
      border-color: var(--green);
    }

    textarea {
      resize: vertical;
      min-height: 76px;
    }

    .submit {
      width: 100%;
      border-radius: 11px;
      padding: 14px;
      margin-top: 16px;
    }

    .send-actions {
      display: grid;
      grid-template-columns: 1fr;
      gap: 9px;
      margin-top: 16px;
    }

    .send-actions .submit {
      margin-top: 0;
    }

    .submit-customer {
      background: #245f9e;
    }

    .hint {
      color: var(--muted);
      font-size: 11px;
      line-height: 1.55;
      margin-top: 9px;
    }

    footer {
      background: #0b3824;
      color: #d7eee0;
      padding: 28px 18px;
      text-align: center;
      font-size: 12px;
    }

    footer strong {
      color: #fff;
      font-size: 17px;
      letter-spacing: 1px;
    }

    .toast {
      position: fixed;
      left: 50%;
      bottom: 20px;
      transform: translate(-50%, 120px);
      background: #173f2b;
      color: #fff;
      padding: 12px 17px;
      border-radius: 99px;
      font-size: 13px;
      z-index: 60;
      transition: transform 0.25s;
      box-shadow: var(--shadow);
      max-width: 90vw;
      text-align: center;
    }

    .toast.show {
      transform: translate(-50%, 0);
    }

    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: #071d13a8;
      display: none;
      align-items: center;
      justify-content: center;
      padding: 18px;
      z-index: 80;
    }

    .modal-backdrop.open {
      display: flex;
    }

    .modal {
      background: #fff;
      border-radius: 18px;
      max-width: 520px;
      width: 100%;
      max-height: 85vh;
      overflow: auto;
      padding: 22px;
      box-shadow: var(--shadow);
    }

    .modal-head {
      display: flex;
      justify-content: space-between;
      align-items: start;
      gap: 12px;
    }

    .modal h3 {
      margin: 0;
      font-size: 21px;
    }

    .modal-close {
      border: 0;
      background: var(--mint);
      color: var(--dark);
      border-radius: 9px;
      width: 35px;
      height: 35px;
      font-size: 20px;
    }

    .modal p {
      color: var(--muted);
      font-size: 14px;
      line-height: 1.7;
    }

    .modal-note {
      padding: 12px;
      border-radius: 10px;
      background: var(--mint);
      font-size: 12px;
      color: var(--dark);
    }

    .zoom-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(4, 18, 11, 0.94);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 18px;
      z-index: 100;
    }

    .zoom-backdrop.open {
      display: flex;
    }

    .zoom-content {
      position: relative;
      width: min(96vw, 900px);
      height: min(90vh, 900px);
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .zoom-content img {
      display: block;
      max-width: 100%;
      max-height: 100%;
      width: auto;
      height: auto;
      object-fit: contain;
      border-radius: 10px;
      background: #fff;
    }

    .zoom-close {
      position: absolute;
      top: -10px;
      right: -5px;
      width: 42px;
      height: 42px;
      border: 0;
      border-radius: 50%;
      background: #fff;
      color: #123b28;
      font-size: 28px;
      line-height: 1;
      z-index: 2;
      box-shadow: 0 3px 16px #0005;
    }

    .zoom-caption {
      position: absolute;
      bottom: -30px;
      left: 0;
      right: 0;
      text-align: center;
      color: #fff;
      font-size: 13px;
      font-weight: 700;
    }

    [hidden] {
      display: none !important;
    }

    @media (max-width: 1100px) {
      .nav-links {
        display: none;
      }
    }

    @media (max-width: 700px) {
      .hero-inner {
        grid-template-columns: 1fr;
        padding: 38px 16px;
        gap: 22px;
      }

      .hero-art {
        min-height: 165px;
      }

      .hero-art .leaf {
        font-size: 58px;
      }

      .section {
        padding: 38px 10px;
      }

      .section-head {
        align-items: flex-start;
        flex-direction: column;
        gap: 7px;
      }

      .products {
        grid-template-columns: repeat(3, minmax(0, 1fr));
        gap: 9px;
      }

      .product-image {
        height: 115px;
        min-height: 115px;
        padding: 5px;
      }

      .product-body {
        padding: 9px;
      }

      .product h3 {
        font-size: 12px;
        line-height: 1.3;
        margin: 7px 0 4px;
      }

      .product-tag {
        font-size: 8px;
        padding: 3px 5px;
      }

      .product-desc {
        font-size: 10px;
        line-height: 1.4;
      }

      .product-bottom {
        display: flex;
        flex-direction: column;
        align-items: stretch;
        gap: 7px;
        margin-top: 9px;
      }

      .price {
        font-size: 11px;
      }

      .product-actions {
        display: flex;
        flex-direction: column;
        gap: 5px;
      }

      .add-btn,
      .detail-btn {
        width: 100%;
        padding: 7px 4px;
        font-size: 10px;
      }

      .how-inner {
        grid-template-columns: 1fr;
        padding: 28px 15px;
      }

      .checkout-layout {
        grid-template-columns: 1fr;
      }

      .panel {
        padding: 16px;
      }

      .nav {
        padding: 10px 14px;
      }

      .brand {
        font-size: 19px;
      }

      .cart-button {
        padding: 9px 11px;
        font-size: 12px;
      }

      .section-head p {
        font-size: 11px;
      }
    }

    @media (max-width: 390px) {
      .products {
        gap: 7px;
      }

      .product-image {
        height: 100px;
        min-height: 100px;
      }

      .product-body {
        padding: 7px;
      }

      .product h3 {
        font-size: 11px;
      }

      .product-desc {
        font-size: 9px;
      }

      .price {
        font-size: 10px;
      }

      .form-grid {
        grid-template-columns: 1fr;
      }

      .field.full {
        grid-column: auto;
      }
    }

    /* RO Store — refined shopping experience */
    :root {
      --green: #087f8c;
      --dark: #07545d;
      --mint: #e9f8f8;
      --lime: #b7eff0;
      --ink: #17383d;
      --muted: #657d80;
      --line: #dcebed;
      --bg: #f5f9fa;
      --shadow: 0 14px 38px rgba(7, 84, 93, 0.10);
    }

    body {
      background: linear-gradient(180deg, #f7fbfc 0%, #f3f8f9 100%);
      letter-spacing: 0.01em;
    }

    .topbar {
      background: linear-gradient(90deg, #064d57, #087f8c);
      letter-spacing: 0.2px;
    }

    header {
      backdrop-filter: blur(14px);
      box-shadow: 0 4px 18px rgba(7, 84, 93, 0.05);
    }

    .brand-mark {
      background: linear-gradient(135deg, #b8f1ec, #d8f8f2);
      box-shadow: 0 5px 14px rgba(8, 127, 140, 0.16);
    }

    .cart-button,
    .add-btn,
    .submit {
      background: linear-gradient(135deg, #087f8c, #0b9aa2);
      box-shadow: 0 6px 14px rgba(8, 127, 140, 0.16);
      transition: transform 0.2s, box-shadow 0.2s, filter 0.2s;
    }

    .cart-button:hover,
    .add-btn:hover,
    .submit:hover {
      transform: translateY(-2px);
      box-shadow: 0 9px 20px rgba(8, 127, 140, 0.23);
      filter: saturate(1.08);
    }

    .hero {
      background:
        radial-gradient(circle at 84% 16%, rgba(173, 244, 235, 0.25), transparent 30%),
        linear-gradient(120deg, #064d57, #087f8c 65%, #16a5a5);
    }

    .hero-art {
      backdrop-filter: blur(8px);
      box-shadow: 0 18px 40px rgba(0, 0, 0, 0.10);
    }

    .section {
      padding-top: 58px;
      padding-bottom: 58px;
    }

    .product {
      border-color: #e2edef;
      border-radius: 20px;
      box-shadow: 0 8px 24px rgba(7, 84, 93, 0.055);
      transition: transform 0.22s, box-shadow 0.22s, border-color 0.22s;
    }

    .product:hover {
      transform: translateY(-5px);
      border-color: #b9e1e4;
      box-shadow: 0 16px 34px rgba(7, 84, 93, 0.12);
    }

    .product-image {
      background: linear-gradient(145deg, #e8f8f7, #f7fbfa);
    }

    .product-tag {
      color: #087f8c;
      background: #e8f7f7;
    }

    .price {
      color: #07545d;
    }

    .detail-btn {
      border-color: #c5e1e3;
      color: #07545d;
      transition: background 0.2s, border-color 0.2s;
    }

    .detail-btn:hover {
      background: #eaf8f8;
      border-color: #8dcdd1;
    }

    .how {
      background: linear-gradient(135deg, #eaf8f7, #f2fbfa);
    }

    .step {
      border: 1px solid #e1eeee;
      box-shadow: 0 8px 22px rgba(7, 84, 93, 0.045);
    }

    .step b {
      background: #c5f1ed;
      color: #07545d;
    }

    .checkout-layout {
      gap: 20px;
    }

    .panel {
      border: 1px solid #e0ebed;
      border-radius: 22px;
      padding: 23px;
      box-shadow: 0 12px 32px rgba(7, 84, 93, 0.065);
    }

    .panel h3 {
      display: flex;
      align-items: center;
      gap: 9px;
      color: #07545d;
      margin-bottom: 18px;
    }

    .total {
      padding: 16px 14px 4px;
      border-top: 1px solid #e7eff0;
      margin-top: 12px;
    }

    .discount-box {
      background: linear-gradient(145deg, #f2fbfa, #f8fcfc);
      border-color: #d7ebec;
      padding: 15px;
    }

    .discount-select {
      border-color: #cfe3e5;
      min-height: 44px;
      transition: border-color 0.2s, box-shadow 0.2s;
    }

    .discount-select:focus {
      outline: 0;
      border-color: #0b929a;
      box-shadow: 0 0 0 4px rgba(11, 146, 154, 0.12);
    }

    .payable-row {
      background: linear-gradient(100deg, #e3f6f5, #f1fbfa);
      border: 1px solid #cce9e8;
      border-radius: 12px;
      padding: 13px;
      margin-top: 12px;
      color: #07545d;
    }

    #order-form {
      width: 100%;
    }

    #payment-method {
      background-color: #fff;
    }

    #payment-method-field {
      margin-top: 15px;
      padding: 14px;
      border: 1px solid #d7ebec;
      border-radius: 13px;
      background: #f8fcfc;
    }

    .field label {
      font-size: 12px;
      letter-spacing: 0.1px;
    }

    input,
    textarea {
      border: 1px solid #d7e6e8;
      border-radius: 11px;
      background: #fbfdfd;
      min-height: 44px;
      transition: border-color 0.2s, box-shadow 0.2s, background 0.2s;
    }

    input:focus,
    textarea:focus {
      outline: 0;
      border-color: #0b929a;
      background: #fff;
      box-shadow: 0 0 0 4px rgba(11, 146, 154, 0.11);
    }

    textarea {
      min-height: 84px;
    }

    .form-grid {
      gap: 14px;
    }

    .submit {
      border-radius: 12px;
      padding: 15px;
      font-size: 13px;
      letter-spacing: 0.1px;
    }

    .submit-customer {
      background: linear-gradient(135deg, #2468a0, #3287bd);
    }

    .hint {
      line-height: 1.65;
    }

    footer {
      background: linear-gradient(110deg, #063e47, #07545d);
    }

    .toast {
      background: #07545d;
    }

    @media (max-width: 700px) {
      .section {
        padding: 38px 13px;
      }

      .products {
        grid-template-columns: repeat(2, minmax(0, 1fr));
        gap: 12px;
      }

      .product-image {
        height: 140px;
        min-height: 140px;
      }

      .product-body {
        padding: 11px;
      }

      .product h3 {
        font-size: 13px;
      }

      .product-desc {
        font-size: 11px;
      }

      .price {
        font-size: 13px;
      }

      .add-btn,
      .detail-btn {
        font-size: 11px;
        padding: 9px 7px;
      }

      .panel {
        padding: 17px;
        border-radius: 18px;
      }

      .checkout-layout {
        gap: 14px;
      }
    }

    @media (max-width: 390px) {
      .products {
        grid-template-columns: repeat(2, minmax(0, 1fr));
        gap: 8px;
      }

      .product-image {
        height: 112px;
        min-height: 112px;
      }

      .product-body {
        padding: 8px;
      }

      .product h3 {
        font-size: 12px;
      }

      .product-desc {
        font-size: 10px;
      }

      .product-bottom {
        gap: 6px;
      }
    }
  </style>
</head>
<body>
  <div class="topbar">
    Selamat datang di RO Store &bull; Pemesanan mudah melalui WhatsApp
  </div>

  <header>
    <nav class="nav">
      <a class="brand" href="#">
        <span class="brand-mark">✳</span>
        RO
      </a>
      <div class="nav-links">
        <a href="#produk">Produk</a>
        <a href="#cara-pesan">Cara Pemesanan</a>
        <a href="#checkout">Checkout</a>
      </div>
      <button class="cart-button" id="go-cart" type="button">
        🛒 Keranjang (<span id="cart-count">0</span>)
      </button>
    </nav>
  </header>

  <main>
    <section class="hero">
      <div class="hero-inner">
        <div>
          <span class="eyebrow">RO &bull; Solusi kebutuhan Kos dan Konsumsi</span>
          <h1>
            Dukung UMKM<br />
            lebih produktif.
          </h1>
          <p>
            Temukan produk RO untuk membantu memenuhi kebutuhan harian Anda. Pilih produk, lihat detailnya, masukkan ke keranjang, lalu kirim pesanan langsung melalui WhatsApp.
          </p>
          <div class="hero-actions">
            <a class="btn btn-primary" href="#produk">Lihat Produk</a>
            <a class="btn btn-light" href="#cara-pesan">Cara Pemesanan</a>
          </div>
        </div>
        <div class="hero-art">
          <div>
            <div class="leaf">🌱</div>
            <strong>Nyaman &bull; Halal &bull; Amanah</strong>
            <span>Mulai pemesanan produk RO di sini</span>
          </div>
        </div>
      </div>
    </section>

    <section class="section" id="produk">
      <div class="section-head">
        <div>
          <div class="section-kicker">Katalog pilihan</div>
          <h2>Produk Pinoz</h2>
        </div>
        <p>16 produk tersedia &bull; Tekan &ldquo;Detail&rdquo; untuk membaca keterangan produk.</p>
      </div>
      <div class="products" id="product-list" aria-live="polite"></div>
    </section>

    <section class="how" id="cara-pesan">
      <div class="how-inner">
        <div class="step">
          <b>01</b>
          <h3>Pilih Produk</h3>
          <p>Jelajahi katalog, baca detail produk, lalu tambahkan produk yang dibutuhkan ke keranjang.</p>
        </div>
        <div class="step">
          <b>02</b>
          <h3>Isi Data Customer</h3>
          <p>Lengkapi nama, alamat, dan detail pesanan agar admin dapat memprosesnya.</p>
        </div>
        <div class="step">
          <b>03</b>
          <h3>Kirim Invoice PDF</h3>
          <p>Sistem membuat invoice PDF dan membuka pilihan berbagi melalui WhatsApp.</p>
        </div>
      </div>
    </section>

    <section class="section" id="checkout">
      <div class="section-head">
        <div>
          <div class="section-kicker">Selesaikan pesanan</div>
          <h2>Keranjang &amp; Data Customer</h2>
        </div>
        <p>Periksa pesanan sebelum dikirim.</p>
      </div>

      <form id="order-form">
        <div class="checkout-layout">
          <div class="panel">
            <h3>🛒 Keranjang Belanja</h3>
            <div id="cart-items">
              <div class="empty">Keranjang masih kosong. Silakan pilih produk terlebih dahulu.</div>
            </div>
            <div class="total">
              <span>Total Pesanan</span>
              <span id="cart-total">Rp0</span>
            </div>
            <div class="discount-box">
              <label for="discount-select">🎁 Pilih Diskon</label>
              <select class="discount-select" id="discount-select">
                <option value="0">Tanpa diskon (0%)</option>
                <option value="5">Diskon 5%</option>
                <option value="7">Diskon 7%</option>
                <option value="10">Diskon 10%</option>
                <option value="25">Diskon 25%</option>
                <option value="30">Diskon 30%</option>
              </select>
              <div class="discount-hint">Diskon dihitung otomatis dari total pesanan.</div>
              <div class="discount-row">
                <span>Potongan diskon</span>
                <strong id="discount-amount">&minus;Rp0</strong>
              </div>
              <div class="payable-row">
                <span>Total Bayar</span>
                <strong id="payable-total">Rp0</strong>
              </div>
            </div>
            <div class="field full" id="payment-method-field">
              <label for="payment-method">Metode pembayaran *</label>
              <select class="discount-select" id="payment-method" name="paymentMethod" required="">
                <option value="">Pilih metode pembayaran</option>
                <option value="Transfer Bank">Transfer Bank</option>
                <option value="QRIS">QRIS</option>
                <option value="E-Wallet">E-Wallet</option>
                <option value="Cash / Tunai">Cash / Tunai</option>
                <option value="COD (Bayar di Tempat)">COD (Bayar di Tempat)</option>
              </select>
            </div>
          </div>

          <div class="panel">
            <h3>Data Customer</h3>
            <div class="form-grid">
              <div class="field full">
                <label for="customer-name">Nama lengkap *</label>
                <input id="customer-name" name="name" placeholder="Nama penerima" required="" />
              </div>
              <div class="field full">
                <label for="street">Nama jalan &amp; nomor rumah *</label>
                <input id="street" placeholder="Contoh: Jl. Merdeka No. 10" required="" />
              </div>
              <div class="field">
                <label for="rt">RT *</label>
                <input id="rt" placeholder="001" required="" />
              </div>
              <div class="field">
                <label for="rw">RW *</label>
                <input id="rw" placeholder="002" required="" />
              </div>
              <div class="field">
                <label for="kelurahan">Kelurahan / Desa *</label>
                <input id="kelurahan" required="" />
              </div>
              <div class="field">
                <label for="kecamatan">Kecamatan *</label>
                <input id="kecamatan" required="" />
              </div>
              <div class="field">
                <label for="kota">Kabupaten / Kota *</label>
                <input id="kota" required="" />
              </div>
              <div class="field">
                <label for="kodepos">Kode Pos *</label>
                <input id="kodepos" inputmode="numeric" placeholder="5 digit" required="" />
              </div>
              <div class="field full">
                <label for="customer-phone">Nomor WhatsApp pelanggan (opsional)</label>
                <input id="customer-phone" type="tel" autocomplete="tel" inputmode="tel" placeholder="Contoh: 081234567890" />
                <div class="hint">Nomor ini menjadi tujuan jika memakai tombol kirim ke pelanggan.</div>
              </div>
              <div class="field full">
                <label for="notes">Catatan pemesanan (opsional)</label>
                <textarea id="notes" placeholder="Patokan alamat atau catatan lainnya"></textarea>
              </div>
            </div>
            <div class="send-actions">
              <button class="submit" id="send-admin-wa" type="submit">
                1. Buat &amp; Bagikan Invoice ke Admin &rarr;
              </button>
              <button class="submit submit-customer" id="send-customer-wa" type="button">
                2. Kirim Invoice ke WhatsApp Pelanggan &rarr;
              </button>
            </div>
            <div class="hint">
              Invoice PDF akan diunduh dan chat WhatsApp dibuka. Lampirkan PDF tersebut di chat, lalu tekan Kirim.
            </div>
          </div>
        </div>
      </form>
    </section>
  </main>

  <footer>
    <strong>RO STORE</strong>
    <p>Solusi kebutuhan harian Anda.</p>
    <span>&copy; <span id="year"></span> RO Store. All rights reserved.</span>
  </footer>

  <div class="toast" id="toast" role="status" aria-live="polite"></div>

  <div class="modal-backdrop" id="detail-modal" role="dialog" aria-modal="true" aria-labelledby="modal-title">
    <div class="modal">
      <div class="modal-head">
        <div>
          <span class="section-kicker">Informasi produk</span>
          <h3 id="modal-title">Detail Produk</h3>
        </div>
        <button class="modal-close" id="close-modal" type="button" aria-label="Tutup">&times;</button>
      </div>
      <p id="modal-description"></p>
      <div class="modal-note">
        Catatan: manfaat, dosis, komposisi, dan cara penggunaan harus mengikuti label resmi produk.
      </div>
      <button class="add-btn" id="modal-add" type="button" style="margin-top: 15px">
        + Tambahkan ke Keranjang
      </button>
    </div>
  </div>

  <div class="zoom-backdrop" id="product-zoom" role="dialog" aria-modal="true" aria-label="Gambar produk ukuran penuh">
    <div class="zoom-content">
      <button class="zoom-close" id="zoom-close" type="button" aria-label="Tutup gambar">&times;</button>
      <img id="zoom-image" src="" alt="Gambar produk diperbesar" />
      <div class="zoom-caption" id="zoom-caption">
        Ketuk di luar gambar atau tombol &times; untuk menutup
      </div>
    </div>
  </div>

  <script>
    "use strict";

    const ADMIN_WA = "62881025173774";

    const PRODUCTS = [
      {
        id: 1,
        name: "Kamar Type A",
        category: "Kos",
        price: 2850000,
        description: "Kamar Kos Type A dengan fasilitas nyaman.",
        image: "https://cdn.phototourl.com/anon/2026-12-28-3d636443-9385-4d38-b108-e5cd12d84112.png",
        icon: "🏠"
      },
      {
        id: 2,
        name: "Kamar Type B",
        category: "Kos",
        price: 2500000,
        description: "Kamar Kos Type B dengan fasilitas pendukung.",
        image: "https://cdn.phototourl.com/anon/2026-12-28-3d636443-9385-4d38-b108-e5cd12d84112.png",
        icon: "🏠"
      },
      {
        id: 3,
        name: "Kamar Type C",
        category: "Kos",
        price: 1800000,
        description: "Kamar Kos Type C.",
        image: "https://cdn.phototourl.com/anon/2026-12-28-3d636443-9385-4d38-b108-e5cd12d84112.png",
        icon: "🏠"
      },
      {
        id: 4,
        name: "Jasa Kebersihan Kamar",
        category: "Layanan Kos",
        price: 250000,
        description: "Layanan kebersihan kamar.",
        image: "https://cdn.phototourl.com/anon/2026-12-29-1bc75b3e-f0b3-4d79-8bff-e1cb06aa33e5.png",
        icon: "🧹"
      },
      {
        id: 5,
        name: "Jasa Cuci Gosok",
        category: "Layanan Kos",
        price: 250000,
        description: "Layanan laundry cuci dan gosok.",
        image: "https://cdn.phototourl.com/anon/2026-12-29-b075c65c-1c36-492d-af99-008a75746ce2.png",
        icon: "👕"
      },
      {
        id: 6,
        name: "Air Galon",
        category: "Kebutuhan Kos",
        price: 30000,
        description: "Air galon untuk kebutuhan penghuni kos.",
        image: "https://cdn.phototourl.com/anon/2026-12-29-3f8ab8fd-da4c-44f6-af4c-42eee88dcc13.jpg",
        icon: "💧"
      },
      {
        id: 7,
        name: "Tea, Coffee, Snack",
        category: "Fasilitas Kos",
        price: 0,
        description: "Fasilitas minuman dan snack gratis di kosan selama Januari 2027.",
        image: "https://cdn.phototourl.com/anon/2026-12-29-4203ff77-27c6-428b-b982-63f61638c75b.png",
        icon: "☕"
      },
      {
        id: 8,
        name: "Home Service",
        category: "Layanan Kos",
        price: 0,
        description: "Layanan home service.",
        image: "",
        icon: "🏠"
      },
      {
        id: 11,
        name: "Green Tea Lemonade - Cup Cup Delight",
        category: "Minuman",
        price: 12000,
        description: "Minuman segar perpaduan green tea dan lemonade dengan sensasi rasa menyegarkan.",
        image: "https://cdn.phototourl.com/anon/2026-12-28-d5bdc540-4be2-47c2-868f-f1c320df0fca.jpg",
        icon: "🍵"
      },
      {
        id: 12,
        name: "Es Pisang Ijo - Cup Cup Delight",
        category: "Dessert",
        price: 15000,
        description: "Hidangan khas dengan pisang berbalut adonan hijau, disajikan bersama saus manis dan pelengkap.",
        image: "https://cdn.phototourl.com/anon/2026-12-28-f21d746d-4bef-4ed5-a59c-d0fabace4e9d.jpg",
        icon: "🍌"
      },
      {
        id: 13,
        name: "Risol Sayur Jamur Kuping isi 3 - Cup Cup Delight",
        category: "Snack",
        price: 10000,
        description: "Risol gurih dengan isian sayuran dan jamur kuping, cocok sebagai camilan.",
        image: "https://cdn.phototourl.com/anon/2026-12-28-fb20c5f9-8d23-473f-800d-504ac8f9d9e4.jpg",
        icon: "🥟"
      },
      {
        id: 14,
        name: "Puding Strawberry Cream - Cup Cup Delight",
        category: "Dessert",
        price: 10000,
        description: "Puding lembut dengan topping buah strawberry dan cream.",
        image: "https://cdn.phototourl.com/anon/2026-12-28-c3567672-a537-41b5-958e-61a646b387ae.jpg",
        icon: "🍓"
      },
      {
        id: 15,
        name: "Puding Oreo Cream - Cup Cup Delight",
        category: "Dessert",
        price: 12000,
        description: "Puding lembut dengan topping Oreo dan cream.",
        image: "https://cdn.phototourl.com/anon/2026-12-28-c3567672-a537-41b5-958e-61a646b387ae.jpg",
        icon: "🍮"
      },
      {
        id: 16,
        name: "Free Snack Special Promotion (Bolu Pandan) - Cup Cup Delight",
        category: "Snack",
        price: 0,
        description: "Pilihan camilan spesial. Detail menu dan harga dapat disesuaikan.",
        image: "https://cdn.phototourl.com/anon/2026-12-28-21294b99-1741-4531-bea5-13a447a66117.jpg",
        icon: "🍱"
      },
      {
        id: 17,
        name: "Delivery Fee Wonosobo Area",
        category: "Makanan",
        price: 15000,
        description: "Biaya pengiriman area Wonosobo.",
        image: "https://cdn.phototourl.com/anon/2026-12-29-dcf62607-2715-4e21-8549-3092a00e25d2.png",
        icon: "🍛"
      },
      {
        id: 18,
        name: "Free Delivery fee Wonosobo Area min Order 5 items",
        category: "Paket Makanan",
        price: 0,
        description: "Gratis biaya pengiriman area Wonosobo untuk minimal pemesanan 5 item.",
        image: "https://cdn.phototourl.com/anon/2026-12-29-0080b35d-a40e-411f-a668-18e7fdbbf4f5.png",
        icon: "🍱"
      }
    ];

    let cart = [];
    let selectedProductId = null;
    let toastTimer = null;

    const $ = id => document.getElementById(id);

    const rupiah = value =>
      new Intl.NumberFormat("id-ID", {
        style: "currency",
        currency: "IDR",
        maximumFractionDigits: 0
      }).format(value);

    function escapeHTML(value) {
      return String(value).replace(/[&<>"']/g, ch => ({
        "&": "&amp;",
        "<": "&lt;",
        ">": "&gt;",
        '"': "&quot;",
        "'": "&#39;"
      }[ch]));
    }

    function shortDescription(text) {
      return text.length > 115 ? text.slice(0, 112).trim() + "…" : text;
    }

    function normalizeWhatsAppNumber(raw) {
      let digits = String(raw || "").replace(/\D/g, "");
      if (digits.startsWith("0")) {
        digits = "62" + digits.slice(1);
      } else if (digits.startsWith("8")) {
        digits = "62" + digits;
      }
      return /^62[0-9]{8,13}$/.test(digits) ? digits : "";
    }

    function showToast(message) {
      $("toast").textContent = message;
      $("toast").classList.add("show");
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => $("toast").classList.remove("show"), 2400);
    }

    function renderProducts() {
      $("product-list").innerHTML = PRODUCTS.map(p => `
        <article class="product">
          <div class="product-image">
            ${p.image
              ? `<img src="${p.image}" alt="${escapeHTML(p.name)}" loading="lazy" decoding="async" tabindex="0" role="button" aria-label="Perbesar gambar ${escapeHTML(p.name)}" onclick="openProductZoom(${p.id})" onkeydown="if(event.key==='Enter'||event.key===' '){event.preventDefault();openProductZoom(${p.id})}" onerror="this.hidden=true;this.parentElement.querySelector('.placeholder').hidden=false">`
              : ""
            }
            <div class="placeholder" ${p.image ? "hidden" : ""}>
              <b>${p.icon}</b>
              <span>RO STORE • ${escapeHTML(p.category.toUpperCase())}</span>
            </div>
          </div>
          <div class="product-body">
            <span class="product-tag">${escapeHTML(p.category)}</span>
            <h3>${escapeHTML(p.name)}</h3>
            <div class="product-desc">${escapeHTML(shortDescription(p.description))}</div>
            <div class="product-bottom">
              <span class="price">${p.price > 0 ? rupiah(p.price) : "Hubungi admin"}</span>
              <div class="product-actions">
                <button class="detail-btn" type="button" data-detail="${p.id}">Detail</button>
                <button class="add-btn" type="button" data-add="${p.id}">+ Keranjang</button>
              </div>
            </div>
          </div>
        </article>
      `).join("");
    }

    function openProductZoom(id) {
      const p = PRODUCTS.find(x => x.id === Number(id));
      if (!p || !p.image) {
        showToast("Gambar produk belum tersedia");
        return;
      }
      $("zoom-image").src = p.image;
      $("zoom-image").alt = p.name;
      $("zoom-caption").textContent = p.name;
      $("product-zoom").classList.add("open");
      $("zoom-close").focus();
    }

    function closeProductZoom() {
      $("product-zoom").classList.remove("open");
      $("zoom-image").src = "";
    }

    function addToCart(id) {
      const p = PRODUCTS.find(x => x.id === Number(id));
      if (!p) return;
      const old = cart.find(x => x.id === p.id);
      if (old) {
        old.qty++;
      } else {
        cart.push({ ...p, qty: 1 });
      }
      renderCart();
      showToast(p.name + " ditambahkan ke keranjang");
    }

    function changeQty(id, delta) {
      const item = cart.find(x => x.id === Number(id));
      if (!item) return;
      item.qty += delta;
      if (item.qty <= 0) {
        cart = cart.filter(x => x.id !== Number(id));
      }
      renderCart();
    }

    function removeItem(id) {
      cart = cart.filter(x => x.id !== Number(id));
      renderCart();
      showToast("Produk dihapus dari keranjang");
    }

    function getTotals() {
      const total = cart.reduce((s, x) => s + x.price * x.qty, 0);
      const discountRate = Number($("discount-select").value || 0);
      const discountAmount = Math.round((total * discountRate) / 100);
      return {
        total,
        discountRate,
        discountAmount,
        payableTotal: total - discountAmount
      };
    }

    function renderCart() {
      const count = cart.reduce((s, x) => s + x.qty, 0);
      const t = getTotals();

      $("cart-count").textContent = count;
      $("cart-total").textContent = rupiah(t.total);
      $("discount-amount").textContent = "−" + rupiah(t.discountAmount);
      $("payable-total").textContent = rupiah(t.payableTotal);

      $("cart-items").innerHTML = cart.length
        ? cart.map(x => `
            <div class="cart-row">
              <div>
                <strong>${escapeHTML(x.name)}</strong>
                <small>${rupiah(x.price)} / produk</small><br>
                <button class="remove" type="button" data-remove="${x.id}">Hapus produk</button>
              </div>
              <div class="qty">
                <button type="button" aria-label="Kurangi jumlah" data-qty="${x.id}" data-delta="-1">−</button>
                <b>${x.qty}</b>
                <button type="button" aria-label="Tambah jumlah" data-qty="${x.id}" data-delta="1">+</button>
              </div>
            </div>
          `).join("")
        : '<div class="empty">Keranjang masih kosong. Silakan pilih produk terlebih dahulu.</div>';
    }

    function openDetails(id) {
      const p = PRODUCTS.find(x => x.id === Number(id));
      if (!p) return;
      selectedProductId = p.id;
      $("modal-title").textContent = p.name;
      $("modal-description").textContent = p.description + " Harga: " + rupiah(p.price) + ".";
      $("detail-modal").classList.add("open");
      $("close-modal").focus();
    }

    function closeDetails() {
      $("detail-modal").classList.remove("open");
      selectedProductId = null;
    }

    $("product-list").addEventListener("click", e => {
      const a = e.target.closest("[data-add]");
      const d = e.target.closest("[data-detail]");
      if (a) addToCart(a.dataset.add);
      if (d) openDetails(d.dataset.detail);
    });

    $("cart-items").addEventListener("click", e => {
      const q = e.target.closest("[data-qty]");
      const r = e.target.closest("[data-remove]");
      if (q) changeQty(q.dataset.qty, Number(q.dataset.delta));
      if (r) removeItem(r.dataset.remove);
    });

    $("discount-select").addEventListener("change", renderCart);
    $("go-cart").addEventListener("click", () => $("checkout").scrollIntoView({ behavior: "smooth" }));
    $("zoom-close").addEventListener("click", closeProductZoom);
    $("product-zoom").addEventListener("click", e => {
      if (e.target === $("product-zoom")) closeProductZoom();
    });
    $("close-modal").addEventListener("click", closeDetails);
    $("modal-add").addEventListener("click", () => {
      if (selectedProductId !== null) addToCart(selectedProductId);
      closeDetails();
    });
    $("detail-modal").addEventListener("click", e => {
      if (e.target === $("detail-modal")) closeDetails();
    });
    document.addEventListener("keydown", e => {
      if (e.key === "Escape") {
        closeDetails();
        closeProductZoom();
      }
    });

    function makeInvoiceNumber() {
      const d = new Date();
      const pad = n => String(n).padStart(2, "0");
      const dateCode = String(d.getFullYear()).slice(-2) + pad(d.getMonth() + 1) + pad(d.getDate());
      const secondCode = pad(d.getSeconds());
      const digits = String($("customer-phone").value || "").replace(/\D/g, "");
      const customerCode = digits.slice(-5).padStart(5, "0");
      return "RO-" + dateCode + secondCode + customerCode;
    }

    function createInvoicePDF() {
      if (!cart.length) {
        alert("Keranjang masih kosong. Silakan pilih produk terlebih dahulu.");
        $("produk").scrollIntoView({ behavior: "smooth" });
        return null;
      }

      if (!window.jspdf || !window.jspdf.jsPDF) {
        alert("Library PDF belum berhasil dimuat. Periksa koneksi internet lalu muat ulang halaman.");
        return null;
      }

      const { jsPDF } = window.jspdf;
      const doc = new jsPDF({ orientation: "portrait", unit: "mm", format: "a4" });
      const val = id => $(id).value.trim();
      const totals = getTotals();
      const paymentMethod = val("payment-method") || "-";
      const invoiceNo = makeInvoiceNumber();
      const date = new Date().toLocaleDateString("id-ID", {
        day: "2-digit",
        month: "long",
        year: "numeric"
      });

      // Palet invoice tosca ala RumahOxygen: deep teal, turquoise, mint.
      const teal = [0, 137, 145];
      const deep = [0, 91, 99];
      const mint = [225, 248, 246];
      const pale = [241, 251, 250];
      const ink = [40, 65, 67];

      // Header utama
      doc.setFillColor(...deep);
      doc.rect(0, 0, 210, 42, "F");
      doc.setFillColor(...teal);
      doc.rect(0, 38, 210, 4, "F");

      doc.setTextColor(255, 255, 255);
      doc.setFont("helvetica", "bold");
      doc.setFontSize(23);
      doc.text("RO STORE", 15, 19);

      doc.setFontSize(11);
      doc.text("INVOICE PEMESANAN", 15, 29);

      doc.setFont("helvetica", "normal");
      doc.setFontSize(9);
      doc.text("Solusi kebutuhan harian Anda", 15, 36);

      doc.setFont("helvetica", "bold");
      doc.setFontSize(9);
      doc.text("No: " + invoiceNo, 195, 19, { align: "right" });

      doc.setFont("helvetica", "normal");
      doc.text("Tanggal: " + date, 195, 27, { align: "right" });

      let y = 53;
      doc.setTextColor(...deep);
      doc.setFont("helvetica", "bold");
      doc.setFontSize(12);
      doc.text("DATA CUSTOMER", 15, y);

      doc.setDrawColor(...teal);
      doc.setLineWidth(0.7);
      doc.line(15, y + 2, 195, y + 2);
      y += 10;

      const rows = [
        ["Nama", val("customer-name")],
        ["WhatsApp", val("customer-phone") || "-"],
        ["Alamat", val("street")],
        ["RT/RW", val("rt") + "/" + val("rw")],
        ["Desa/Kelurahan", val("kelurahan")],
        ["Kecamatan", val("kecamatan")],
        ["Kabupaten/Kota", val("kota")],
        ["Kode Pos", val("kodepos")]
      ];

      doc.setFontSize(9);
      rows.forEach(([label, value]) => {
        doc.setTextColor(...ink);
        doc.setFont("helvetica", "bold");
        doc.text(label, 15, y);
        doc.setFont("helvetica", "normal");
        const lines = doc.splitTextToSize(String(value || "-"), 130);
        doc.text(lines, 55, y);
        y += Math.max(6, lines.length * 4.5);
      });

      y += 5;
      doc.setFont("helvetica", "bold");
      doc.setFontSize(12);
      doc.setTextColor(...deep);
      doc.text("DETAIL PESANAN", 15, y);
      doc.setDrawColor(...teal);
      doc.line(15, y + 2, 195, y + 2);
      y += 9;

      function tableHeader() {
        doc.setFillColor(...teal);
        doc.roundedRect(15, y, 180, 10, 1.5, 1.5, "F");
        doc.setTextColor(255, 255, 255);
        doc.setFont("helvetica", "bold");
        doc.setFontSize(8);
        doc.text("PRODUK", 18, y + 6.5);
        doc.text("QTY", 130, y + 6.5, { align: "center" });
        doc.text("HARGA SATUAN", 160, y + 6.5, { align: "right" });
        doc.text("JUMLAH", 192, y + 6.5, { align: "right" });
        y += 15;
      }

      tableHeader();

      cart.forEach(item => {
        const lines = doc.splitTextToSize(item.name, 88);
        const h = Math.max(9, lines.length * 4.2 + 3);
        if (y + h > 258) {
          doc.addPage();
          y = 20;
          tableHeader();
        }
        doc.setFont("helvetica", "normal");
        doc.setFontSize(8);
        doc.setTextColor(...ink);
        doc.text(lines, 18, y);
        doc.text(String(item.qty), 130, y, { align: "center" });
        doc.text(rupiah(item.price), 160, y, { align: "right" });
        doc.text(rupiah(item.price * item.qty), 192, y, { align: "right" });
        y += h;
        doc.setDrawColor(218, 237, 235);
        doc.line(15, y - 3, 195, y - 3);
      });

      if (y + 45 > 275) {
        doc.addPage();
        y = 25;
      }

      y += 8;
      doc.setFontSize(9);
      doc.setTextColor(...ink);
      doc.setFont("helvetica", "normal");
      doc.text("Total Pesanan", 125, y);
      doc.text(rupiah(totals.total), 192, y, { align: "right" });

      y += 7;
      doc.text("Diskon (" + totals.discountRate + "%)", 125, y);
      doc.text("-" + rupiah(totals.discountAmount), 192, y, { align: "right" });

      y += 10;
      doc.setFillColor(...mint);
      doc.roundedRect(116, y - 7, 79, 17, 2, 2, "F");
      doc.setDrawColor(...teal);
      doc.roundedRect(116, y - 7, 79, 17, 2, 2, "S");
      doc.setTextColor(...deep);
      doc.setFont("helvetica", "bold");
      doc.setFontSize(10);
      doc.text("TOTAL BAYAR", 121, y + 3);
      doc.text(rupiah(totals.payableTotal), 192, y + 3, { align: "right" });

      y += 17;
      doc.setFont("helvetica", "bold");
      doc.setFontSize(9);
      doc.setTextColor(...deep);
      doc.text("Metode Pembayaran", 121, y);
      doc.setFont("helvetica", "normal");
      doc.setTextColor(...ink);
      doc.text(paymentMethod, 192, y, { align: "right" });

      y += 13;
      if (y > 275) {
        doc.addPage();
        y = 25;
      }

      doc.setTextColor(...deep);
      doc.setFont("helvetica", "bold");
      doc.setFontSize(9);
      doc.text("Catatan:", 15, y);

      y += 5;
      doc.setFont("helvetica", "normal");
      doc.setTextColor(...ink);
      const note = doc.splitTextToSize(val("notes") || "-", 175);
      doc.text(note, 15, y);

      y += note.length * 4.5 + 10;
      if (y > 275) {
        doc.addPage();
        y = 25;
      }

      doc.setTextColor(...teal);
      doc.setFont("helvetica", "bold");
      doc.setFontSize(10);
      doc.text("Terima kasih telah mempercayakan", 105, y, { align: "center" });
      doc.text("kebutuhan Anda kepada RO Store.", 105, y + 6, { align: "center" });

      const pages = doc.internal.getNumberOfPages();
      for (let p = 1; p <= pages; p++) {
        doc.setPage(p);
        doc.setFillColor(...teal);
        doc.rect(0, 286, 210, 11, "F");
        doc.setFont("helvetica", "normal");
        doc.setFontSize(8);
        doc.setTextColor(255, 255, 255);
        doc.text("RO Store | " + invoiceNo + " | Halaman " + p + "/" + pages, 105, 293, { align: "center" });
      }

      const filename = invoiceNo + ".pdf";
      const blob = doc.output("blob");
      const file = new File([blob], filename, { type: "application/pdf" });
      return { file, blob, filename, invoiceNo, totals, paymentMethod };
    }

    function buildWhatsAppMessage(invoice) {
      const val = id => $(id).value.trim();
      const t = invoice.totals;
      const lines = cart
        .map(x => "- " + x.name + " x " + x.qty + " | " + rupiah(x.price * x.qty))
        .join("\n");

      return [
        "*INVOICE Rumah Oxygen*",
        "No. Invoice                  : " + invoice.invoiceNo,
        "",
        "*DATA CUSTOMER*",
        "Nama                         : " + val("customer-name"),
        "No. WhatsApp              : " + (val("customer-phone") || "-"),
        "Metode Pembayaran      : " + invoice.paymentMethod,
        "Alamat                       : " + val("street"),
        "RT/RW                         : " + val("rt") + "/" + val("rw"),
        "Desa/Kelurahan           : " + val("kelurahan"),
        "Kecamatan                 : " + val("kecamatan"),
        "Kabupaten/Kota           : " + val("kota"),
        "Kode Pos                    : " + val("kodepos"),
        "",
        "*DETAIL PESANAN*",
        lines,
        "",
        "*TOTAL PESANAN            : " + rupiah(t.total) + "*",
        "Diskon                        : " + t.discountRate + "%",
        "Potongan Diskon           : -" + rupiah(t.discountAmount),
        "*TOTAL BAYAR                : " + rupiah(t.payableTotal) + "*",
        "Catatan                      : " + (val("notes") || "-"),
        "",
        "Invoice PDF disiapkan. Terima kasih telah menggunakan layanan Rumah Oxygen."
      ].join("\n");
    }

    async function sendInvoice(destination) {
      const form = $("order-form");
      if (!form.reportValidity()) return;

      if (!cart.length) {
        alert("Keranjang masih kosong. Silakan pilih produk terlebih dahulu.");
        $("produk").scrollIntoView({ behavior: "smooth" });
        return;
      }

      const target =
        destination === "customer"
          ? normalizeWhatsAppNumber($("customer-phone").value)
          : ADMIN_WA;

      if (destination === "customer" && !target) {
        alert("Masukkan nomor WhatsApp pelanggan yang valid, contoh 081234567890.");
        $("customer-phone").focus();
        return;
      }

      if (!/^[0-9]{9,15}$/.test(target)) {
        alert("Nomor WhatsApp tujuan belum benar. Periksa nomor admin atau pelanggan.");
        return;
      }

      const invoice = createInvoicePDF();
      if (!invoice) return;

      const message = buildWhatsAppMessage(invoice);
      const url = URL.createObjectURL(invoice.blob);
      const a = document.createElement("a");
      a.href = url;
      a.download = invoice.filename;
      a.style.display = "none";
      document.body.appendChild(a);
      a.click();
      a.remove();
      setTimeout(() => URL.revokeObjectURL(url), 60000);

      const wa = "https://wa.me/" + target + "?text=" + encodeURIComponent(message);
      const win = window.open(wa, "_blank");
      if (!win) window.location.href = wa;

      const recipient = destination === "customer" ? "pelanggan" : "admin";
      alert(
        "Chat WhatsApp " +
          recipient +
          " sudah diarahkan ke nomor " +
          target +
          ". Invoice PDF telah diunduh; lampirkan PDF tersebut di chat, lalu tekan Kirim."
      );
    }

    $("order-form").addEventListener("submit", e => {
      e.preventDefault();
      sendInvoice("admin");
    });

    $("send-customer-wa").addEventListener("click", () => sendInvoice("customer"));

    $("year").textContent = new Date().getFullYear();
    renderProducts();
    renderCart();
  </script>
</body>
</html>
