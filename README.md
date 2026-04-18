[deepseek_html_20260418_46fa34.html](https://github.com/user-attachments/files/26854063/deepseek_html_20260418_46fa34.html)
# merci<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0, user-scalable=yes">
    <title>Mercí — Премиальная школьная форма | Индивидуальный пошив и готовые комплекты</title>
    <meta name="description" content="Премиальная школьная форма Mercí — элегантность и качество. Индивидуальный пошив, выездная примерка, гарантия 2 года. Доставка по всей России.">
    <meta name="keywords" content="школьная форма, премиум, Mercí, индивидуальный пошив, школьная форма для девочек, для мальчиков">
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;600;700;900&family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        :root {
            --burgundy: #6B2737;
            --burgundy-light: #8B3A4D;
            --cream: #FAF8F5;
            --cream-dark: #F5F0EA;
            --dark: #1C1C1C;
            --gold: #C9A961;
            --gold-light: #E8D7B0;
            --gold-dark: #B8944F;
            --gray: #8A8A8A;
            --border: #E5E0D8;
            --shadow: 0 10px 40px rgba(107, 39, 55, 0.1);
            --shadow-hover: 0 20px 60px rgba(107, 39, 55, 0.15);
        }

        html {
            scroll-behavior: smooth;
        }

        body {
            font-family: 'Inter', sans-serif;
            background: var(--cream);
            color: var(--dark);
            line-height: 1.6;
            overflow-x: hidden;
        }

        h1, h2, h3, h4 {
            font-family: 'Playfair Display', serif;
        }

        /* Loading */
        .loader {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: var(--burgundy);
            display: flex;
            align-items: center;
            justify-content: center;
            z-index: 99999;
            transition: opacity 0.5s, visibility 0.5s;
        }

        .loader.hide {
            opacity: 0;
            visibility: hidden;
        }

        .loader-text {
            font-family: 'Playfair Display', serif;
            font-size: 3.5rem;
            color: var(--gold);
            font-style: italic;
            animation: fadeInOut 2s ease-in-out infinite;
        }

        @keyframes fadeInOut {
            0%, 100% { opacity: 0.4; }
            50% { opacity: 1; }
        }

        /* Header */
        header {
            position: fixed;
            top: 0;
            width: 100%;
            background: rgba(250, 248, 245, 0.98);
            backdrop-filter: blur(10px);
            z-index: 1000;
            border-bottom: 1px solid var(--border);
            transition: all 0.3s;
        }

        header.scrolled {
            box-shadow: var(--shadow);
        }

        nav {
            max-width: 1400px;
            margin: 0 auto;
            padding: 1.5rem 2rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            font-family: 'Playfair Display', serif;
            font-size: 2rem;
            font-weight: 700;
            font-style: italic;
            color: var(--burgundy);
            cursor: pointer;
            position: relative;
        }

        .logo::after {
            content: '';
            position: absolute;
            bottom: -5px;
            left: 0;
            width: 0;
            height: 2px;
            background: var(--gold);
            transition: width 0.3s;
        }

        .logo:hover::after {
            width: 100%;
        }

        .nav-menu {
            display: flex;
            gap: 3rem;
            list-style: none;
        }

        .nav-menu a {
            color: var(--dark);
            text-decoration: none;
            font-weight: 500;
            font-size: 0.95rem;
            transition: color 0.3s;
            position: relative;
            padding: 0.5rem 0;
        }

        .nav-menu a::after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 0;
            width: 0;
            height: 2px;
            background: var(--gold);
            transition: width 0.3s;
        }

        .nav-menu a:hover::after,
        .nav-menu a.active::after {
            width: 100%;
        }

        .nav-menu a:hover,
        .nav-menu a.active {
            color: var(--burgundy);
        }

        .nav-icons {
            display: flex;
            gap: 1.5rem;
            align-items: center;
        }

        .nav-btn {
            background: none;
            border: none;
            font-size: 1.3rem;
            cursor: pointer;
            color: var(--dark);
            transition: all 0.3s;
            position: relative;
        }

        .nav-btn:hover {
            color: var(--gold);
            transform: translateY(-2px);
        }

        .cart-badge {
            position: absolute;
            top: -8px;
            right: -8px;
            background: var(--gold);
            color: var(--dark);
            font-size: 0.7rem;
            padding: 2px 6px;
            border-radius: 10px;
            font-weight: 700;
            display: none;
        }

        .burger {
            display: none;
            flex-direction: column;
            gap: 4px;
            background: none;
            border: none;
            cursor: pointer;
        }

        .burger span {
            width: 25px;
            height: 2px;
            background: var(--burgundy);
            transition: all 0.3s;
        }

        /* Mobile Menu */
        .mobile-menu {
            position: fixed;
            top: 0;
            right: -100%;
            width: 100%;
            max-width: 400px;
            height: 100vh;
            background: white;
            z-index: 2000;
            transition: right 0.4s;
            overflow-y: auto;
        }

        .mobile-menu.active {
            right: 0;
        }

        .mobile-header {
            padding: 2rem;
            border-bottom: 1px solid var(--border);
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .mobile-close {
            background: none;
            border: none;
            font-size: 2rem;
            color: var(--burgundy);
            cursor: pointer;
        }

        .mobile-links {
            padding: 2rem;
        }

        .mobile-links a {
            display: block;
            padding: 1rem 0;
            color: var(--dark);
            text-decoration: none;
            font-weight: 500;
            border-bottom: 1px solid var(--border);
            transition: all 0.3s;
        }

        .mobile-links a:hover,
        .mobile-links a.active {
            color: var(--gold);
            padding-left: 10px;
        }

        .overlay {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.5);
            z-index: 1999;
        }

        .overlay.active {
            display: block;
        }

        /* Pages */
        .page {
            display: none;
            animation: pageIn 0.5s ease-out;
        }

        .page.active {
            display: block;
        }

        @keyframes pageIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }

        /* Hero */
        .hero {
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            background: linear-gradient(135deg, var(--burgundy) 0%, #4A1F2B 100%);
            position: relative;
            overflow: hidden;
        }

        .hero::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: url('data:image/svg+xml,<svg width="100" height="100" xmlns="http://www.w3.org/2000/svg"><rect width="100" height="100" fill="none"/><path d="M0 0 L50 50 L100 0 L100 100 L0 100 Z" fill="rgba(255,255,255,0.02)"/></svg>');
            animation: bgMove 30s linear infinite;
        }

        @keyframes bgMove {
            0% { transform: translate(0, 0); }
            100% { transform: translate(100px, 100px); }
        }

        .hero-content {
            text-align: center;
            max-width: 900px;
            padding: 2rem;
            position: relative;
            z-index: 1;
            animation: fadeUp 1s ease-out;
        }

        @keyframes fadeUp {
            from { opacity: 0; transform: translateY(40px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .hero-badge {
            display: inline-block;
            padding: 0.5rem 1.5rem;
            border: 1px solid var(--gold);
            color: var(--gold);
            font-size: 0.85rem;
            letter-spacing: 2px;
            text-transform: uppercase;
            margin-bottom: 2rem;
            font-weight: 600;
        }

        .hero h1 {
            font-size: clamp(3rem, 8vw, 6rem);
            color: white;
            margin-bottom: 1.5rem;
            font-weight: 900;
        }

        .hero-subtitle {
            font-size: clamp(1.1rem, 3vw, 1.6rem);
            color: var(--gold-light);
            margin-bottom: 3rem;
            font-weight: 300;
        }

        .hero-buttons {
            display: flex;
            gap: 1.5rem;
            justify-content: center;
            flex-wrap: wrap;
        }

        /* Buttons */
        .btn {
            padding: 1rem 2.5rem;
            font-size: 0.95rem;
            font-weight: 600;
            border: none;
            cursor: pointer;
            text-decoration: none;
            transition: all 0.3s;
            display: inline-block;
            text-transform: uppercase;
            letter-spacing: 1px;
            font-family: 'Inter', sans-serif;
        }

        .btn-primary {
            background: var(--gold);
            color: var(--dark);
            border: 2px solid var(--gold);
        }

        .btn-primary:hover {
            background: var(--gold-dark);
            border-color: var(--gold-dark);
            transform: translateY(-2px);
            box-shadow: 0 10px 30px rgba(201, 169, 97, 0.3);
        }

        .btn-outline {
            background: transparent;
            color: white;
            border: 2px solid white;
        }

        .btn-outline:hover {
            background: white;
            color: var(--burgundy);
        }

        .btn-secondary {
            background: transparent;
            color: var(--burgundy);
            border: 2px solid var(--burgundy);
        }

        .btn-secondary:hover {
            background: var(--burgundy);
            color: white;
        }

        /* Section */
        .section {
            padding: clamp(4rem, 10vw, 7rem) 2rem;
        }

        .container {
            max-width: 1400px;
            margin: 0 auto;
        }

        .section-header {
            text-align: center;
            margin-bottom: 4rem;
        }

        .section-badge {
            display: inline-block;
            padding: 0.4rem 1.2rem;
            background: var(--burgundy);
            color: white;
            font-size: 0.8rem;
            letter-spacing: 2px;
            text-transform: uppercase;
            margin-bottom: 1rem;
            font-weight: 600;
        }

        .section-title {
            font-size: clamp(2.5rem, 5vw, 4rem);
            color: var(--burgundy);
            margin-bottom: 1rem;
            position: relative;
            display: inline-block;
        }

        .section-title::after {
            content: '';
            display: block;
            width: 60px;
            height: 3px;
            background: var(--gold);
            margin: 1rem auto 0;
        }

        .section-subtitle {
            font-size: 1.1rem;
            color: var(--gray);
            max-width: 600px;
            margin: 0 auto;
        }

        /* Statistics */
        .stats-section {
            background: linear-gradient(135deg, var(--burgundy) 0%, var(--burgundy-light) 100%);
            color: white;
            padding: 5rem 2rem;
        }

        .stats-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 3rem;
            max-width: 1200px;
            margin: 0 auto;
        }

        .stat-item {
            text-align: center;
            opacity: 0;
            transform: translateY(30px);
            transition: all 0.6s;
        }

        .stat-item.visible {
            opacity: 1;
            transform: translateY(0);
        }

        .stat-number {
            font-size: 4rem;
            font-weight: 900;
            color: var(--gold);
            font-family: 'Playfair Display', serif;
            margin-bottom: 0.5rem;
            line-height: 1;
        }

        .stat-label {
            font-size: 1.1rem;
            opacity: 0.9;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        /* Features */
        .features {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 2.5rem;
        }

        .feature {
            background: white;
            padding: 3rem 2rem;
            text-align: center;
            border: 1px solid var(--border);
            transition: all 0.3s;
            opacity: 0;
            transform: translateY(30px);
        }

        .feature.visible {
            opacity: 1;
            transform: translateY(0);
        }

        .feature:hover {
            transform: translateY(-10px);
            box-shadow: var(--shadow-hover);
            border-color: var(--gold);
        }

        .feature-icon {
            font-size: 3.5rem;
            margin-bottom: 1.5rem;
        }

        .feature h3 {
            font-size: 1.5rem;
            color: var(--burgundy);
            margin-bottom: 1rem;
        }

        .feature p {
            color: var(--gray);
            line-height: 1.8;
        }

        /* Collections */
        .collections {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
            gap: 2rem;
        }

        .collection {
            position: relative;
            height: 500px;
            overflow: hidden;
            cursor: pointer;
            opacity: 0;
            transform: translateY(30px);
            transition: all 0.5s;
        }

        .collection.visible {
            opacity: 1;
            transform: translateY(0);
        }

        .collection-img {
            width: 100%;
            height: 100%;
            background: linear-gradient(135deg, var(--burgundy), var(--dark));
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 7rem;
            transition: transform 0.6s;
        }

        .collection:hover .collection-img {
            transform: scale(1.1);
        }

        .collection::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: linear-gradient(to top, rgba(0, 0, 0, 0.8) 0%, transparent 60%);
            z-index: 1;
        }

        .collection-info {
            position: absolute;
            bottom: 0;
            left: 0;
            right: 0;
            padding: 2.5rem;
            z-index: 2;
            color: white;
        }

        .collection h3 {
            font-size: 2.2rem;
            margin-bottom: 0.8rem;
        }

        .collection p {
            opacity: 0.9;
            margin-bottom: 1rem;
        }

        .collection-link {
            color: var(--gold);
            font-weight: 600;
            text-transform: uppercase;
            font-size: 0.9rem;
            letter-spacing: 1px;
        }

        /* Products */
        .filters {
            display: flex;
            gap: 1rem;
            justify-content: center;
            margin-bottom: 3rem;
            flex-wrap: wrap;
            align-items: center;
        }

        .filter-btn {
            padding: 0.8rem 2rem;
            background: white;
            border: 2px solid var(--burgundy);
            color: var(--burgundy);
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s;
            text-transform: uppercase;
            font-size: 0.85rem;
            letter-spacing: 1px;
        }

        .filter-btn:hover,
        .filter-btn.active {
            background: var(--gold);
            border-color: var(--gold);
            color: var(--dark);
        }

        .price-filter {
            display: flex;
            align-items: center;
            gap: 1rem;
            margin-left: 2rem;
            padding-left: 2rem;
            border-left: 1px solid var(--border);
        }

        .price-filter label {
            font-weight: 600;
            color: var(--burgundy);
        }

        .price-filter select {
            padding: 0.8rem;
            border: 2px solid var(--burgundy);
            background: white;
            color: var(--burgundy);
            font-weight: 600;
            cursor: pointer;
        }

        .products {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
            gap: 2.5rem;
        }

        .product {
            background: white;
            border: 1px solid var(--border);
            overflow: hidden;
            cursor: pointer;
            transition: all 0.3s;
            opacity: 0;
            transform: translateY(30px);
        }

        .product.visible {
            opacity: 1;
            transform: translateY(0);
        }

        .product:hover {
            transform: translateY(-10px);
            box-shadow: var(--shadow-hover);
            border-color: var(--gold);
        }

        .product-img {
            width: 100%;
            height: 400px;
            background: linear-gradient(135deg, var(--cream), #F0EBE3);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 6rem;
            position: relative;
            overflow: hidden;
        }

        .product-badge {
            position: absolute;
            top: 1rem;
            left: 1rem;
            padding: 0.5rem 1rem;
            background: var(--gold);
            color: var(--dark);
            font-size: 0.75rem;
            font-weight: 700;
            letter-spacing: 1px;
        }

        .product-heart {
            position: absolute;
            top: 1rem;
            right: 1rem;
            width: 40px;
            height: 40px;
            background: white;
            border: none;
            border-radius: 50%;
            font-size: 1.2rem;
            cursor: pointer;
            transition: all 0.3s;
            box-shadow: var(--shadow);
        }

        .product-heart:hover {
            background: var(--burgundy);
            color: white;
            transform: scale(1.1);
        }

        .product-info {
            padding: 2rem;
        }

        .product-category {
            font-size: 0.85rem;
            color: var(--gold);
            text-transform: uppercase;
            letter-spacing: 1px;
            margin-bottom: 0.5rem;
            font-weight: 600;
        }

        .product-name {
            font-size: 1.4rem;
            color: var(--dark);
            margin-bottom: 1rem;
        }

        .product-price {
            font-size: 2rem;
            font-weight: 700;
            color: var(--burgundy);
            font-family: 'Playfair Display', serif;
            margin-bottom: 1.5rem;
        }

        .product-actions {
            display: flex;
            gap: 1rem;
        }

        /* Reviews Slider */
        .reviews-container {
            position: relative;
            overflow: hidden;
        }

        .reviews {
            display: flex;
            gap: 2rem;
            overflow-x: auto;
            scroll-behavior: smooth;
            scroll-snap-type: x mandatory;
            padding: 2rem 0;
            -webkit-overflow-scrolling: touch;
        }

        .reviews::-webkit-scrollbar {
            display: none;
        }

        .review {
            min-width: 400px;
            max-width: 400px;
            background: white;
            padding: 2.5rem;
            border: 1px solid var(--border);
            flex-shrink: 0;
            scroll-snap-align: start;
            opacity: 0;
            transform: translateY(30px);
            transition: all 0.5s;
        }

        .review.visible {
            opacity: 1;
            transform: translateY(0);
        }

        .review-stars {
            color: var(--gold);
            font-size: 1.2rem;
            margin-bottom: 1.5rem;
        }

        .review-text {
            font-style: italic;
            line-height: 1.9;
            color: var(--dark);
            margin-bottom: 2rem;
        }

        .review-author {
            display: flex;
            gap: 1rem;
            align-items: center;
        }

        .review-avatar {
            width: 60px;
            height: 60px;
            background: linear-gradient(135deg, var(--burgundy), var(--gold));
            color: white;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: 700;
            font-size: 1.3rem;
        }

        .review-name {
            font-weight: 600;
            color: var(--burgundy);
        }

        .review-location {
            color: var(--gray);
            font-size: 0.9rem;
        }

        .reviews-dots {
            display: flex;
            justify-content: center;
            gap: 0.8rem;
            margin-top: 2rem;
        }

        .review-dot {
            width: 12px;
            height: 12px;
            border-radius: 50%;
            background: var(--border);
            cursor: pointer;
            transition: all 0.3s;
            border: 2px solid transparent;
        }

        .review-dot.active {
            background: var(--gold);
            transform: scale(1.2);
            border-color: var(--burgundy);
        }

        /* Calculator Page */
        .calculator-container {
            max-width: 900px;
            margin: 0 auto;
            background: white;
            padding: 3rem;
            border: 1px solid var(--border);
            box-shadow: var(--shadow);
        }

        .calculator-form {
            display: grid;
            gap: 2rem;
        }

        .calc-group {
            border: 1px solid var(--border);
            padding: 2rem;
            transition: all 0.3s;
        }

        .calc-group:hover {
            border-color: var(--gold);
            box-shadow: var(--shadow);
        }

        .calc-group h3 {
            color: var(--burgundy);
            margin-bottom: 1.5rem;
            font-size: 1.3rem;
            display: flex;
            align-items: center;
            gap: 0.5rem;
        }

        .calc-group h3::after {
            content: '';
            flex: 1;
            height: 1px;
            background: var(--gold);
            margin-left: 1rem;
        }

        .radio-group {
            display: flex;
            gap: 2rem;
            flex-wrap: wrap;
        }

        .radio-item {
            display: flex;
            align-items: center;
            gap: 0.5rem;
            cursor: pointer;
            padding: 1rem 1.5rem;
            border: 2px solid var(--border);
            transition: all 0.3s;
            flex: 1;
            min-width: 150px;
        }

        .radio-item:hover {
            border-color: var(--gold);
        }

        .radio-item input {
            display: none;
        }

        .radio-item input:checked + span {
            color: var(--burgundy);
            font-weight: 600;
        }

        .radio-item input:checked ~ .radio-check {
            background: var(--gold);
            border-color: var(--gold);
        }

        .radio-check {
            width: 20px;
            height: 20px;
            border: 2px solid var(--border);
            border-radius: 50%;
            margin-left: auto;
            transition: all 0.3s;
        }

        .checkbox-group {
            display: grid;
            gap: 1rem;
        }

        .checkbox-item {
            display: flex;
            align-items: center;
            gap: 1rem;
            padding: 1rem;
            border: 1px solid var(--border);
            cursor: pointer;
            transition: all 0.3s;
        }

        .checkbox-item:hover {
            background: var(--cream);
            border-color: var(--gold);
        }

        .checkbox-item input {
            display: none;
        }

        .checkbox-box {
            width: 24px;
            height: 24px;
            border: 2px solid var(--burgundy);
            display: flex;
            align-items: center;
            justify-content: center;
            transition: all 0.3s;
            flex-shrink: 0;
        }

        .checkbox-item input:checked ~ .checkbox-box {
            background: var(--gold);
            border-color: var(--gold);
        }

        .checkbox-box::after {
            content: '✓';
            color: var(--dark);
            font-weight: 700;
            opacity: 0;
            transition: all 0.3s;
        }

        .checkbox-item input:checked ~ .checkbox-box::after {
            opacity: 1;
        }

        .checkbox-info {
            flex: 1;
        }

        .checkbox-name {
            font-weight: 600;
            color: var(--dark);
        }

        .checkbox-price {
            color: var(--burgundy);
            font-weight: 700;
            font-family: 'Playfair Display', serif;
        }

        .calc-total {
            background: linear-gradient(135deg, var(--burgundy), var(--burgundy-light));
            color: white;
            padding: 2rem;
            text-align: center;
            margin-top: 2rem;
        }

        .calc-total-label {
            text-transform: uppercase;
            letter-spacing: 2px;
            font-size: 0.9rem;
            opacity: 0.9;
            margin-bottom: 0.5rem;
        }

        .calc-total-price {
            font-size: 3.5rem;
            font-weight: 900;
            color: var(--gold);
            font-family: 'Playfair Display', serif;
            margin-bottom: 1.5rem;
        }

        /* Size Table Page */
        .size-tabs {
            display: flex;
            gap: 1rem;
            margin-bottom: 3rem;
            justify-content: center;
            border-bottom: 2px solid var(--border);
            padding-bottom: 1rem;
        }

        .size-tab {
            padding: 1rem 3rem;
            background: none;
            border: none;
            font-weight: 600;
            cursor: pointer;
            color: var(--gray);
            transition: all 0.3s;
            position: relative;
            font-size: 1.1rem;
        }

        .size-tab::after {
            content: '';
            position: absolute;
            bottom: -1rem;
            left: 0;
            width: 0;
            height: 3px;
            background: var(--gold);
            transition: width 0.3s;
        }

        .size-tab.active {
            color: var(--burgundy);
        }

        .size-tab.active::after {
            width: 100%;
        }

        .size-table {
            width: 100%;
            border-collapse: collapse;
            margin-bottom: 3rem;
            background: white;
            box-shadow: var(--shadow);
        }

        .size-table th,
        .size-table td {
            padding: 1.2rem;
            text-align: center;
            border: 1px solid var(--border);
        }

        .size-table th {
            background: var(--burgundy);
            color: white;
            font-weight: 600;
            text-transform: uppercase;
            letter-spacing: 1px;
            font-size: 0.9rem;
        }

        .size-table td {
            color: var(--dark);
        }

        .size-table tr:hover td {
            background: var(--cream);
        }

        .size-guide {
            background: white;
            padding: 3rem;
            border: 1px solid var(--border);
            margin-top: 3rem;
        }

        .size-guide h3 {
            color: var(--burgundy);
            margin-bottom: 2rem;
            font-size: 1.8rem;
        }

        .guide-steps {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
        }

        .guide-step {
            display: flex;
            gap: 1rem;
            align-items: flex-start;
        }

        .step-number {
            width: 40px;
            height: 40px;
            background: var(--gold);
            color: var(--dark);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: 700;
            flex-shrink: 0;
        }

        .step-content h4 {
            color: var(--burgundy);
            margin-bottom: 0.5rem;
        }

        .step-content p {
            color: var(--gray);
            font-size: 0.95rem;
            line-height: 1.6;
        }

        /* Modal */
        .modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.8);
            z-index: 3000;
            align-items: center;
            justify-content: center;
            padding: 2rem;
            overflow-y: auto;
        }

        .modal.active {
            display: flex;
        }

        .modal-content {
            background: white;
            width: 100%;
            max-width: 1100px;
            position: relative;
            animation: modalIn 0.4s;
            box-shadow: 0 25px 80px rgba(0, 0, 0, 0.4);
        }

        @keyframes modalIn {
            from { opacity: 0; transform: scale(0.9); }
            to { opacity: 1; transform: scale(1); }
        }

        .modal-close {
            position: absolute;
            top: 1.5rem;
            right: 1.5rem;
            width: 50px;
            height: 50px;
            background: var(--burgundy);
            color: white;
            border: none;
            font-size: 1.5rem;
            cursor: pointer;
            z-index: 10;
            transition: all 0.3s;
        }

        .modal-close:hover {
            background: var(--gold);
            color: var(--dark);
            transform: rotate(90deg);
        }

        .modal-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 3rem;
            padding: 3rem;
        }

        .modal-img {
            width: 100%;
            height: 600px;
            background: linear-gradient(135deg, var(--cream), #F0EBE3);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 10rem;
        }

        .modal-info h2 {
            font-size: 2.5rem;
            color: var(--burgundy);
            margin-bottom: 1rem;
        }

        .modal-price {
            font-size: 2.5rem;
            font-weight: 700;
            color: var(--burgundy);
            font-family: 'Playfair Display', serif;
            margin-bottom: 2rem;
        }

        .modal-desc {
            line-height: 1.9;
            color: var(--gray);
            margin-bottom: 2rem;
        }

        .size-selector,
        .color-selector {
            margin-bottom: 2rem;
        }

        .selector-label {
            font-weight: 600;
            margin-bottom: 1rem;
            display: block;
            color: var(--burgundy);
        }

        .sizes {
            display: flex;
            gap: 1rem;
            flex-wrap: wrap;
        }

        .size-btn {
            width: 60px;
            height: 60px;
            background: white;
            border: 2px solid var(--border);
            cursor: pointer;
            font-weight: 600;
            transition: all 0.3s;
        }

        .size-btn:hover,
        .size-btn.active {
            background: var(--gold);
            border-color: var(--gold);
            color: var(--dark);
        }

        .colors {
            display: flex;
            gap: 1rem;
        }

        .color-btn {
            width: 50px;
            height: 50px;
            border: 3px solid transparent;
            border-radius: 50%;
            cursor: pointer;
            transition: all 0.3s;
        }

        .color-btn:hover,
        .color-btn.active {
            border-color: var(--burgundy);
            transform: scale(1.1);
            box-shadow: 0 0 0 3px var(--gold);
        }

        .add-cart {
            display: flex;
            gap: 1rem;
            margin-top: 2rem;
        }

        .qty {
            display: flex;
            border: 2px solid var(--border);
        }

        .qty-btn {
            width: 50px;
            height: 55px;
            background: white;
            border: none;
            font-size: 1.3rem;
            cursor: pointer;
            transition: all 0.3s;
        }

        .qty-btn:hover {
            background: var(--burgundy);
            color: white;
        }

        .qty-num {
            width: 70px;
            text-align: center;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: 700;
        }

        /* Order Modal Form */
        .order-form {
            padding: 2rem;
            background: var(--cream);
            margin-top: 2rem;
            border: 1px solid var(--gold);
        }

        .order-form h3 {
            color: var(--burgundy);
            margin-bottom: 1.5rem;
            text-align: center;
        }

        .form-group {
            margin-bottom: 1.5rem;
        }

        .form-group label {
            display: block;
            margin-bottom: 0.5rem;
            font-weight: 600;
            color: var(--burgundy);
        }

        .form-group input,
        .form-group textarea {
            width: 100%;
            padding: 1rem;
            border: 2px solid var(--border);
            font-family: 'Inter', sans-serif;
            transition: all 0.3s;
        }

        .form-group input:focus,
        .form-group textarea:focus {
            outline: none;
            border-color: var(--gold);
        }

        /* Cart */
        .cart {
            position: fixed;
            top: 0;
            right: -100%;
            width: 100%;
            max-width: 450px;
            height: 100vh;
            background: white;
            z-index: 4000;
            box-shadow: -5px 0 30px rgba(0, 0, 0, 0.2);
            transition: right 0.4s;
            display: flex;
            flex-direction: column;
        }

        .cart.active {
            right: 0;
        }

        .cart-header {
            padding: 2rem;
            border-bottom: 2px solid var(--gold);
            display: flex;
            justify-content: space-between;
            align-items: center;
            background: var(--burgundy);
            color: white;
        }

        .cart-title {
            font-size: 1.8rem;
            color: var(--gold);
        }

        .cart-items {
            flex: 1;
            overflow-y: auto;
            padding: 2rem;
        }

        .cart-empty {
            text-align: center;
            padding: 4rem 2rem;
            color: var(--gray);
        }

        .cart-empty-icon {
            font-size: 4rem;
            margin-bottom: 1rem;
            opacity: 0.3;
        }

        .cart-item {
            display: flex;
            gap: 1.5rem;
            padding: 1.5rem 0;
            border-bottom: 1px solid var(--border);
            animation: slideIn 0.3s;
        }

        @keyframes slideIn {
            from { opacity: 0; transform: translateX(20px); }
            to { opacity: 1; transform: translateX(0); }
        }

        .cart-item-img {
            width: 100px;
            height: 100px;
            background: var(--cream);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 3rem;
            flex-shrink: 0;
            border: 1px solid var(--border);
        }

        .cart-item-info {
            flex: 1;
        }

        .cart-item-name {
            font-weight: 600;
            margin-bottom: 0.5rem;
            color: var(--burgundy);
        }

        .cart-item-price {
            color: var(--burgundy);
            font-weight: 700;
            font-size: 1.2rem;
            margin-bottom: 1rem;
            font-family: 'Playfair Display', serif;
        }

        .cart-item-controls {
            display: flex;
            gap: 1rem;
            align-items: center;
        }

        .cart-qty-btn {
            width: 30px;
            height: 30px;
            background: var(--cream);
            border: 1px solid var(--border);
            cursor: pointer;
            font-weight: 700;
            transition: all 0.3s;
        }

        .cart-qty-btn:hover {
            background: var(--burgundy);
            color: white;
            border-color: var(--burgundy);
        }

        .cart-remove {
            margin-left: auto;
            background: none;
            border: none;
            color: var(--burgundy);
            cursor: pointer;
            font-size: 1.2rem;
            transition: all 0.3s;
        }

        .cart-remove:hover {
            color: var(--gold);
            transform: scale(1.2);
        }

        .cart-footer {
            padding: 2rem;
            border-top: 3px solid var(--gold);
            background: var(--cream);
        }

        .cart-total {
            display: flex;
            justify-content: space-between;
            font-size: 1.5rem;
            font-weight: 700;
            margin-bottom: 1.5rem;
            color: var(--burgundy);
        }

        .cart-actions {
            display: flex;
            flex-direction: column;
            gap: 1rem;
        }

        .btn-continue {
            background: transparent;
            border: 2px solid var(--burgundy);
            color: var(--burgundy);
            padding: 1rem;
            text-align: center;
            cursor: pointer;
            font-weight: 600;
            transition: all 0.3s;
        }

        .btn-continue:hover {
            background: var(--burgundy);
            color: white;
        }

        /* Footer */
        footer {
            background: var(--dark);
            color: var(--cream);
            padding: 4rem 2rem 2rem;
        }

        .footer-grid {
            max-width: 1400px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 3rem;
            margin-bottom: 3rem;
        }

        .footer-section h4 {
            color: var(--gold);
            margin-bottom: 1.5rem;
            font-size: 1.2rem;
        }

        .footer-section a {
            color: var(--cream);
            opacity: 0.8;
            text-decoration: none;
            display: block;
            margin-bottom: 0.8rem;
            transition: all 0.3s;
        }

        .footer-section a:hover {
            opacity: 1;
            color: var(--gold);
            padding-left: 5px;
        }

        .footer-bottom {
            text-align: center;
            padding-top: 2rem;
            border-top: 1px solid rgba(255, 255, 255, 0.1);
            opacity: 0.7;
        }

        /* Responsive */
        @media (max-width: 968px) {
            .nav-menu {
                display: none;
            }

            .burger {
                display: flex;
            }

            .modal-grid {
                grid-template-columns: 1fr;
                padding: 2rem;
            }

            .modal-img {
                height: 400px;
                font-size: 6rem;
            }

            .collections {
                grid-template-columns: 1fr;
            }

            .products {
                grid-template-columns: 1fr;
            }

            .review {
                min-width: 300px;
                max-width: 300px;
            }

            .cart {
                max-width: 100%;
            }

            .price-filter {
                margin-left: 0;
                padding-left: 0;
                border-left: none;
                width: 100%;
                justify-content: center;
                margin-top: 1rem;
            }

            .calculator-container {
                padding: 2rem 1rem;
            }

            .size-table {
                font-size: 0.9rem;
            }

            .size-table th,
            .size-table td {
                padding: 0.8rem;
            }
        }

        @media (max-width: 480px) {
            .hero h1 {
                font-size: 2.5rem;
            }

            .hero-buttons {
                flex-direction: column;
            }

            .btn {
                width: 100%;
            }

            .stat-number {
                font-size: 3rem;
            }

            .calc-total-price {
                font-size: 2.5rem;
            }
        }

        /* Utility */
        .text-center {
            text-align: center;
        }

        .mt-2 {
            margin-top: 2rem;
        }
    </style>
</head>
<body>
    <!-- Loader -->
    <div class="loader" id="loader">
        <div class="loader-text">Mercí</div>
    </div>

    <!-- Header -->
    <header id="header">
        <nav>
            <div class="logo" onclick="navigate('home')">Mercí</div>
            <ul class="nav-menu">
                <li><a class="nav-link active" onclick="navigate('home')">Главная</a></li>
                <li><a class="nav-link" onclick="navigate('catalog')">Каталог</a></li>
                <li><a class="nav-link" onclick="navigate('calculator')">Калькулятор</a></li>
                <li><a class="nav-link" onclick="navigate('sizes')">Размеры</a></li>
                <li><a class="nav-link" onclick="navigate('about')">О бренде</a></li>
                <li><a class="nav-link" onclick="navigate('contacts')">Контакты</a></li>
            </ul>
            <div class="nav-icons">
                <button class="nav-btn" onclick="alert('Поиск')">🔍</button>
                <button class="nav-btn" onclick="alert('Избранное')">♡</button>
                <button class="nav-btn" onclick="toggleCart()">
                    🛍️
                    <span class="cart-badge" id="cartBadge">0</span>
                </button>
            </div>
            <button class="burger" onclick="toggleMobileMenu()">
                <span></span>
                <span></span>
                <span></span>
            </button>
        </nav>
    </header>

    <!-- Mobile Menu -->
    <div class="overlay" id="overlay" onclick="toggleMobileMenu()"></div>
    <div class="mobile-menu" id="mobileMenu">
        <div class="mobile-header">
            <div class="logo">Mercí</div>
            <button class="mobile-close" onclick="toggleMobileMenu()">✕</button>
        </div>
        <div class="mobile-links">
            <a class="mobile-link active" onclick="navigate('home'); toggleMobileMenu();">Главная</a>
            <a class="mobile-link" onclick="navigate('catalog'); toggleMobileMenu();">Каталог</a>
            <a class="mobile-link" onclick="navigate('calculator'); toggleMobileMenu();">Калькулятор</a>
            <a class="mobile-link" onclick="navigate('sizes'); toggleMobileMenu();">Размеры</a>
            <a class="mobile-link" onclick="navigate('about'); toggleMobileMenu();">О бренде</a>
            <a class="mobile-link" onclick="navigate('contacts'); toggleMobileMenu();">Контакты</a>
        </div>
    </div>

    <!-- HOME -->
    <div id="home" class="page active">
        <!-- Hero -->
        <section class="hero">
            <div class="hero-content">
                <div class="hero-badge">Коллекция 2024/2025</div>
                <h1>Mercí</h1>
                <p class="hero-subtitle">Премиальная школьная форма с безупречным вкусом</p>
                <div class="hero-buttons">
                    <button class="btn btn-primary" onclick="navigate('catalog')">Смотреть каталог</button>
                    <button class="btn btn-outline" onclick="navigate('about')">О бренде</button>
                </div>
            </div>
        </section>

        <!-- Stats -->
        <section class="stats-section">
            <div class="stats-grid">
                <div class="stat-item">
                    <div class="stat-number" data-target="15">0</div>
                    <div class="stat-label">Лет опыта</div>
                </div>
                <div class="stat-item">
                    <div class="stat-number" data-target="5000">0</div>
                    <div class="stat-label">Довольных клиентов</div>
                </div>
                <div class="stat-item">
                    <div class="stat-number" data-target="3">0</div>
                    <div class="stat-label">Города доставки</div>
                </div>
                <div class="stat-item">
                    <div class="stat-number" data-target="2">0</div>
                    <div class="stat-label">Года гарантии</div>
                </div>
            </div>
        </section>

        <!-- Features -->
        <section class="section">
            <div class="container">
                <div class="section-header">
                    <div class="section-badge">Преимущества</div>
                    <h2 class="section-title">Почему Mercí</h2>
                    <p class="section-subtitle">Премиум качество и безупречный стиль</p>
                </div>
                <div class="features">
                    <div class="feature">
                        <div class="feature-icon">🇮🇹</div>
                        <h3>Европейские ткани</h3>
                        <p>Эксклюзивные материалы из Италии. Натуральная шерсть, кашемир, премиум хлопок.</p>
                    </div>
                    <div class="feature">
                        <div class="feature-icon">✂️</div>
                        <h3>Индивидуальный пошив</h3>
                        <p>Создаём форму по вашим параметрам. Идеальная посадка и уникальный стиль.</p>
                    </div>
                    <div class="feature">
                        <div class="feature-icon">🏠</div>
                        <h3>Примерка на дому</h3>
                        <p>Бесплатная выездная примерка в удобное время с консультацией стилиста.</p>
                    </div>
                    <div class="feature">
                        <div class="feature-icon">🛡️</div>
                        <h3>Гарантия 2 года</h3>
                        <p>Полная гарантия качества. Бесплатный ремонт и подгонка в течение 2 лет.</p>
                    </div>
                </div>
            </div>
        </section>

        <!-- Collections -->
        <section class="section" style="background: white;">
            <div class="container">
                <div class="section-header">
                    <div class="section-badge">Коллекции</div>
                    <h2 class="section-title">Наши линейки</h2>
                    <p class="section-subtitle">Элегантность для каждого</p>
                </div>
                <div class="collections">
                    <div class="collection" onclick="navigate('catalog', 'girls')">
                        <div class="collection-img">👗</div>
                        <div class="collection-info">
                            <h3>Для девочек</h3>
                            <p>Платья, сарафаны, блузы премиум-класса</p>
                            <div class="collection-link">Смотреть →</div>
                        </div>
                    </div>
                    <div class="collection" onclick="navigate('catalog', 'boys')">
                        <div class="collection-img">🎩</div>
                        <div class="collection-info">
                            <h3>Для мальчиков</h3>
                            <p>Костюмы, пиджаки, брюки классического стиля</p>
                            <div class="collection-link">Смотреть →</div>
                        </div>
                    </div>
                    <div class="collection" onclick="navigate('catalog', 'sport')">
                        <div class="collection-img">⚽</div>
                        <div class="collection-info">
                            <h3>Спортивная форма</h3>
                            <p>Комфорт и стиль для активных занятий</p>
                            <div class="collection-link">Смотреть →</div>
                        </div>
                    </div>
                    <div class="collection" onclick="navigate('catalog', 'accessories')">
                        <div class="collection-img">👔</div>
                        <div class="collection-info">
                            <h3>Аксессуары</h3>
                            <p>Галстуки, бабочки, ремни премиум</p>
                            <div class="collection-link">Смотреть →</div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- Reviews -->
        <section class="section">
            <div class="container">
                <div class="section-header">
                    <div class="section-badge">Отзывы</div>
                    <h2 class="section-title">Что говорят клиенты</h2>
                    <p class="section-subtitle">Более 5000 довольных семей</p>
                </div>
                <div class="reviews-container">
                    <div class="reviews" id="reviewsTrack">
                        <div class="review">
                            <div class="review-stars">★★★★★</div>
                            <p class="review-text">"Невероятное качество! Дочка носит форму уже второй год, выглядит как новая. Ткани приятные, швы идеальные. Премиальный уровень!"</p>
                            <div class="review-author">
                                <div class="review-avatar">ЕМ</div>
                                <div>
                                    <div class="review-name">Елена Морозова</div>
                                    <div class="review-location">Москва</div>
                                </div>
                            </div>
                        </div>
                        <div class="review">
                            <div class="review-stars">★★★★★</div>
                            <p class="review-text">"Заказывали индивидуальный пошив. Результат превзошёл ожидания! Идеальная посадка, безупречное качество материалов."</p>
                            <div class="review-author">
                                <div class="review-avatar">АК</div>
                                <div>
                                    <div class="review-name">Анна Ковалёва</div>
                                    <div class="review-location">Санкт-Петербург</div>
                                </div>
                            </div>
                        </div>
                        <div class="review">
                            <div class="review-stars">★★★★★</div>
                            <p class="review-text">"Покупаем форму в Mercí третий год. Качество стабильно высокое, дети носят с удовольствием. Рекомендуем!"</p>
                            <div class="review-author">
                                <div class="review-avatar">ДС</div>
                                <div>
                                    <div class="review-name">Дмитрий Соколов</div>
                                    <div class="review-location">Казань</div>
                                </div>
                            </div>
                        </div>
                        <div class="review">
                            <div class="review-stars">★★★★★</div>
                            <p class="review-text">"Форма просто восхитительная! Элегантный дизайн, премиальные материалы. Дочка чувствует себя настоящей леди."</p>
                            <div class="review-author">
                                <div class="review-avatar">МП</div>
                                <div>
                                    <div class="review-name">Мария Петрова</div>
                                    <div class="review-location">Екатеринбург</div>
                                </div>
                            </div>
                        </div>
                    </div>
                    <div class="reviews-dots" id="reviewsDots"></div>
                </div>
            </div>
        </section>
    </div>

    <!-- CATALOG -->
    <div id="catalog" class="page">
        <div class="section" style="margin-top: 100px;">
            <div class="container">
                <div class="section-header">
                    <div class="section-badge">Каталог 2024/2025</div>
                    <h2 class="section-title">Наша коллекция</h2>
                    <p class="section-subtitle">Премиальная школьная форма</p>
                </div>
                <div class="filters">
                    <button class="filter-btn active" onclick="filterProducts('all')">Всё</button>
                    <button class="filter-btn" onclick="filterProducts('girls')">Для девочек</button>
                    <button class="filter-btn" onclick="filterProducts('boys')">Для мальчиков</button>
                    <button class="filter-btn" onclick="filterProducts('sport')">Спортивная</button>
                    <button class="filter-btn" onclick="filterProducts('accessories')">Аксессуары</button>
                    <div class="price-filter">
                        <label>Цена:</label>
                        <select id="priceFilter" onchange="filterByPrice()">
                            <option value="all">Все цены</option>
                            <option value="0-5000">До 5 000 ₽</option>
                            <option value="5000-10000">5 000 — 10 000 ₽</option>
                            <option value="10000-15000">10 000 — 15 000 ₽</option>
                            <option value="15000+">От 15 000 ₽</option>
                        </select>
                    </div>
                </div>
                <div class="products" id="productsGrid"></div>
            </div>
        </div>
    </div>

    <!-- CALCULATOR -->
    <div id="calculator" class="page">
        <div class="section" style="margin-top: 100px;">
            <div class="container">
                <div class="section-header">
                    <div class="section-badge">Расчёт стоимости</div>
                    <h2 class="section-title">Калькулятор комплекта</h2>
                    <p class="section-subtitle">Соберите идеальный школьный комплект и узнайте стоимость</p>
                </div>
                
                <div class="calculator-container">
                    <div class="calculator-form">
                        <!-- Grade Selection -->
                        <div class="calc-group">
                            <h3>1. Выберите класс</h3>
                            <div class="radio-group">
                                <label class="radio-item">
                                    <input type="radio" name="grade" value="1-4" checked onchange="calculateTotal()">
                                    <span>1-4 класс</span>
                                    <div class="radio-check"></div>
                                </label>
                                <label class="radio-item">
                                    <input type="radio" name="grade" value="5-9" onchange="calculateTotal()">
                                    <span>5-9 класс</span>
                                    <div class="radio-check"></div>
                                </label>
                                <label class="radio-item">
                                    <input type="radio" name="grade" value="10-11" onchange="calculateTotal()">
                                    <span>10-11 класс</span>
                                    <div class="radio-check"></div>
                                </label>
                            </div>
                        </div>

                        <!-- Gender Selection -->
                        <div class="calc-group">
                            <h3>2. Выберите пол</h3>
                            <div class="radio-group">
                                <label class="radio-item">
                                    <input type="radio" name="gender" value="boy" checked onchange="calculateTotal()">
                                    <span>Мальчик</span>
                                    <div class="radio-check"></div>
                                </label>
                                <label class="radio-item">
                                    <input type="radio" name="gender" value="girl" onchange="calculateTotal()">
                                    <span>Девочка</span>
                                    <div class="radio-check"></div>
                                </label>
                            </div>
                        </div>

                        <!-- Items Selection -->
                        <div class="calc-group">
                            <h3>3. Выберите предметы</h3>
                            <div class="checkbox-group" id="calcItems">
                                <label class="checkbox-item">
                                    <input type="checkbox" value="11900" data-name="Пиджак классический" onchange="calculateTotal()">
                                    <div class="checkbox-box"></div>
                                    <div class="checkbox-info">
                                        <div class="checkbox-name">Пиджак классический</div>
                                    </div>
                                    <div class="checkbox-price">11 900 ₽</div>
                                </label>
                                <label class="checkbox-item" id="itemTrousers">
                                    <input type="checkbox" value="7500" data-name="Брюки классические" onchange="calculateTotal()">
                                    <div class="checkbox-box"></div>
                                    <div class="checkbox-info">
                                        <div class="checkbox-name">Брюки классические</div>
                                    </div>
                                    <div class="checkbox-price">7 500 ₽</div>
                                </label>
                                <label class="checkbox-item" id="itemSkirt" style="display: none;">
                                    <input type="checkbox" value="6900" data-name="Юбка-плиссе" onchange="calculateTotal()">
                                    <div class="checkbox-box"></div>
                                    <div class="checkbox-info">
                                        <div class="checkbox-name">Юбка-плиссе</div>
                                    </div>
                                    <div class="checkbox-price">6 900 ₽</div>
                                </label>
                                <label class="checkbox-item">
                                    <input type="checkbox" value="6900" data-name="Жилет" onchange="calculateTotal()">
                                    <div class="checkbox-box"></div>
                                    <div class="checkbox-info">
                                        <div class="checkbox-name">Жилет</div>
                                    </div>
                                    <div class="checkbox-price">6 900 ₽</div>
                                </label>
                                <label class="checkbox-item" id="itemShirt">
                                    <input type="checkbox" value="5600" data-name="Рубашка премиум" onchange="calculateTotal()">
                                    <div class="checkbox-box"></div>
                                    <div class="checkbox-info">
                                        <div class="checkbox-name">Рубашка премиум (2 шт.)</div>
                                    </div>
                                    <div class="checkbox-price">5 600 ₽</div>
                                </label>
                                <label class="checkbox-item" id="itemBlouse" style="display: none;">
                                    <input type="checkbox" value="5200" data-name="Блузка белая" onchange="calculateTotal()">
                                    <div class="checkbox-box"></div>
                                    <div class="checkbox-info">
                                        <div class="checkbox-name">Блузка белая (2 шт.)</div>
                                    </div>
                                    <div class="checkbox-price">5 200 ₽</div>
                                </label>
                                <label class="checkbox-item">
                                    <input type="checkbox" value="2400" data-name="Галстук" onchange="calculateTotal()">
                                    <div class="checkbox-box"></div>
                                    <div class="checkbox-info">
                                        <div class="checkbox-name">Галстук/бабочка</div>
                                    </div>
                                    <div class="checkbox-price">2 400 ₽</div>
                                </label>
                            </div>
                        </div>

                        <!-- Total -->
                        <div class="calc-total">
                            <div class="calc-total-label">Итоговая стоимость комплекта</div>
                            <div class="calc-total-price" id="calcTotalPrice">0 ₽</div>
                            <button class="btn btn-primary" onclick="openOrderModal()">Заказать комплект</button>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- SIZES -->
    <div id="sizes" class="page">
        <div class="section" style="margin-top: 100px;">
            <div class="container">
                <div class="section-header">
                    <div class="section-badge">Справочник</div>
                    <h2 class="section-title">Таблица размеров</h2>
                    <p class="section-subtitle">Подберите идеальный размер для ребёнка</p>
                </div>

                <div class="size-tabs">
                    <button class="size-tab active" onclick="switchSizeTab('boys')">Для мальчиков</button>
                    <button class="size-tab" onclick="switchSizeTab('girls')">Для девочек</button>
                </div>

                <!-- Boys Table -->
                <div id="boysTable" class="size-content">
                    <table class="size-table">
                        <thead>
                            <tr>
                                <th>Размер</th>
                                <th>Рост (см)</th>
                                <th>Обхват груди (см)</th>
                                <th>Обхват талии (см)</th>
                                <th>Возраст</th>
                            </tr>
                        </thead>
                        <tbody>
                            <tr>
                                <td><strong>122</strong></td>
                                <td>116-122</td>
                                <td>60-64</td>
                                <td>54-58</td>
                                <td>6-7 лет</td>
                            </tr>
                            <tr>
                                <td><strong>128</strong></td>
                                <td>122-128</td>
                                <td>64-68</td>
                                <td>56-60</td>
                                <td>7-8 лет</td>
                            </tr>
                            <tr>
                                <td><strong>134</strong></td>
                                <td>128-134</td>
                                <td>68-72</td>
                                <td>58-62</td>
                                <td>8-9 лет</td>
                            </tr>
                            <tr>
                                <td><strong>140</strong></td>
                                <td>134-140</td>
                                <td>72-76</td>
                                <td>60-64</td>
                                <td>9-10 лет</td>
                            </tr>
                            <tr>
                                <td><strong>146</strong></td>
                                <td>140-146</td>
                                <td>76-80</td>
                                <td>64-68</td>
                                <td>10-11 лет</td>
                            </tr>
                            <tr>
                                <td><strong>152</strong></td>
                                <td>146-152</td>
                                <td>80-84</td>
                                <td>68-72</td>
                                <td>11-12 лет</td>
                            </tr>
                            <tr>
                                <td><strong>158</strong></td>
                                <td>152-158</td>
                                <td>84-88</td>
                                <td>72-76</td>
                                <td>12-13 лет</td>
                            </tr>
                            <tr>
                                <td><strong>164</strong></td>
                                <td>158-164</td>
                                <td>88-92</td>
                                <td>76-80</td>
                                <td>13-14 лет</td>
                            </tr>
                            <tr>
                                <td><strong>170</strong></td>
                                <td>164-170</td>
                                <td>92-96</td>
                                <td>80-84</td>
                                <td>14-15 лет</td>
                            </tr>
                        </tbody>
                    </table>
                </div>

                <!-- Girls Table -->
                <div id="girlsTable" class="size-content" style="display: none;">
                    <table class="size-table">
                        <thead>
                            <tr>
                                <th>Размер</th>
                                <th>Рост (см)</th>
                                <th>Обхват груди (см)</th>
                                <th>Обхват талии (см)</th>
                                <th>Обхват бёдер (см)</th>
                                <th>Возраст</th>
                            </tr>
                        </thead>
                        <tbody>
                            <tr>
                                <td><strong>122</strong></td>
                                <td>116-122</td>
                                <td>60-64</td>
                                <td>54-58</td>
                                <td>62-66</td>
                                <td>6-7 лет</td>
                            </tr>
                            <tr>
                                <td><strong>128</strong></td>
                                <td>122-128</td>
                                <td>64-68</td>
                                <td>56-60</td>
                                <td>66-70</td>
                                <td>7-8 лет</td>
                            </tr>
                            <tr>
                                <td><strong>134</strong></td>
                                <td>128-134</td>
                                <td>68-72</td>
                                <td>58-62</td>
                                <td>70-74</td>
                                <td>8-9 лет</td>
                            </tr>
                            <tr>
                                <td><strong>140</strong></td>
                                <td>134-140</td>
                                <td>72-76</td>
                                <td>60-64</td>
                                <td>74-78</td>
                                <td>9-10 лет</td>
                            </tr>
                            <tr>
                                <td><strong>146</strong></td>
                                <td>140-146</td>
                                <td>76-80</td>
                                <td>64-68</td>
                                <td>78-82</td>
                                <td>10-11 лет</td>
                            </tr>
                            <tr>
                                <td><strong>152</strong></td>
                                <td>146-152</td>
                                <td>80-84</td>
                                <td>68-72</td>
                                <td>82-86</td>
                                <td>11-12 лет</td>
                            </tr>
                            <tr>
                                <td><strong>158</strong></td>
                                <td>152-158</td>
                                <td>84-88</td>
                                <td>72-76</td>
                                <td>86-90</td>
                                <td>12-13 лет</td>
                            </tr>
                            <tr>
                                <td><strong>164</strong></td>
                                <td>158-164</td>
                                <td>88-92</td>
                                <td>76-80</td>
                                <td>90-94</td>
                                <td>13-14 лет</td>
                            </tr>
                            <tr>
                                <td><strong>170</strong></td>
                                <td>164-170</td>
                                <td>92-96</td>
                                <td>80-84</td>
                                <td>94-98</td>
                                <td>14-15 лет</td>
                            </tr>
                        </tbody>
                    </table>
                </div>

                <!-- How to Measure -->
                <div class="size-guide">
                    <h3>Как снять мерки правильно</h3>
                    <div class="guide-steps">
                        <div class="guide-step">
                            <div class="step-number">1</div>
                            <div class="step-content">
                                <h4>Рост</h4>
                                <p>Измеряйте без обуви, спиной к стене. Ребёнок должен стоять прямо, пятки и лопатки касаются стены.</p>
                            </div>
                        </div>
                        <div class="guide-step">
                            <div class="step-number">2</div>
                            <div class="step-content">
                                <h4>Обхват груди</h4>
                                <p>Лента проходит по наиболее выступающим точкам грудной клетки и спины. Не затягивайте сильно.</p>
                            </div>
                        </div>
                        <div class="guide-step">
                            <div class="step-number">3</div>
                            <div class="step-content">
                                <h4>Обхват талии</h4>
                                <p>Измеряйте по самому узкому месту туловища. Обычно это 2-3 см выше пупка.</p>
                            </div>
                        </div>
                        <div class="guide-step">
                            <div class="step-number">4</div>
                            <div class="step-content">
                                <h4>Обхват бёдер</h4>
                                <p>Для девочек: лента проходит по наиболее выступающим точкам ягодиц и бёдер.</p>
                            </div>
                        </div>
                    </div>
                    <div style="margin-top: 3rem; padding: 2rem; background: var(--cream); border-left: 4px solid var(--gold);">
                        <strong style="color: var(--burgundy); display: block; margin-bottom: 0.5rem;">💡 Рекомендация:</strong>
                        Если ребёнок находится между размерами, выбирайте больший размер. Школьная форма Mercí предусматривает запас на вырост (3-5 см), но при необходимости мы бесплатно подгоним изделие по фигуре в течение года.
                    </div>
                    <button class="btn btn-primary mt-2" onclick="openHelpModal()">Помочь с выбором размера</button>
                </div>
            </div>
        </div>
    </div>

    <!-- ABOUT -->
    <div id="about" class="page">
        <div class="section" style="margin-top: 100px;">
            <div class="container">
                <div class="section-header">
                    <div class="section-badge">О нас</div>
                    <h2 class="section-title">Философия Mercí</h2>
                    <p class="section-subtitle">История элегантности и качества</p>
                </div>
                <div style="max-width: 900px; margin: 0 auto; line-height: 2; font-size: 1.1rem;">
                    <p style="margin-bottom: 2rem;">
                        <strong style="color: var(--burgundy); font-size: 1.3rem;">Mercí</strong> — это философия, где школьная форма становится инструментом самовыражения, не теряя элегантности.
                    </p>
                    <p style="margin-bottom: 2rem;">
                        Мы создаём форму из премиальных тканей европейского производства: итальянской шерсти, шотландского кашемира, египетского хлопка. Каждое изделие проходит строгий контроль качества.
                    </p>
                    <p>
                        Наши дизайнеры работают над тем, чтобы каждая модель сочетала классическую элегантность с современными трендами, обеспечивая комфорт и уверенность в себе каждому ребёнку.
                    </p>
                </div>
            </div>
        </div>
    </div>

    <!-- CONTACTS -->
    <div id="contacts" class="page">
        <div class="section" style="margin-top: 100px;">
            <div class="container">
                <div class="section-header">
                    <div class="section-badge">Контакты</div>
                    <h2 class="section-title">Свяжитесь с нами</h2>
                    <p class="section-subtitle">Мы всегда рады помочь</p>
                </div>
                <div class="features">
                    <div class="feature">
                        <div class="feature-icon">📍</div>
                        <h3>Адрес</h3>
                        <p>Москва, ул. Тверская, 15<br>ТЦ "Премьер", 3 этаж<br>Пн-Вс: 10:00 - 21:00</p>
                    </div>
                    <div class="feature">
                        <div class="feature-icon">📞</div>
                        <h3>Телефоны</h3>
                        <p>+7 (495) 123-45-67<br>+7 (800) 555-77-88<br>Звонок бесплатный</p>
                    </div>
                    <div class="feature">
                        <div class="feature-icon">✉️</div>
                        <h3>Email</h3>
                        <p>info@merci-uniform.ru<br>order@merci-uniform.ru<br>Ответим в течение 2 часов</p>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- Product Modal -->
    <div id="modal" class="modal">
        <div class="modal-content">
            <button class="modal-close" onclick="closeModal()">✕</button>
            <div class="modal-grid" id="modalContent"></div>
        </div>
    </div>

    <!-- Order Modal (for calculator) -->
    <div id="orderModal" class="modal">
        <div class="modal-content" style="max-width: 600px;">
            <button class="modal-close" onclick="closeOrderModal()">✕</button>
            <div class="order-form">
                <h3>Заказать комплект</h3>
                <div class="form-group">
                    <label>Ваше имя</label>
                    <input type="text" id="orderName" placeholder="Иван Иванов">
                </div>
                <div class="form-group">
                    <label>Телефон</label>
                    <input type="tel" id="orderPhone" placeholder="+7 (999) 999-99-99">
                </div>
                <div class="form-group">
                    <label>Email</label>
                    <input type="email" id="orderEmail" placeholder="email@example.com">
                </div>
                <div class="form-group">
                    <label>Выбранный комплект</label>
                    <textarea id="orderItems" rows="3" readonly style="background: var(--cream);"></textarea>
                </div>
                <div class="form-group">
                    <label>Итоговая сумма</label>
                    <input type="text" id="orderTotal" readonly style="background: var(--cream); font-weight: 700; color: var(--burgundy); font-size: 1.2rem;">
                </div>
                <button class="btn btn-primary" style="width: 100%;" onclick="submitOrder()">Отправить заказ</button>
            </div>
        </div>
    </div>

    <!-- Help Modal (for sizes) -->
    <div id="helpModal" class="modal">
        <div class="modal-content" style="max-width: 500px;">
            <button class="modal-close" onclick="closeHelpModal()">✕</button>
            <div class="order-form">
                <h3>Помощь с выбором размера</h3>
                <p style="margin-bottom: 1.5rem; color: var(--gray);">Оставьте заявку, и наш стилист свяжется с вами для консультации.</p>
                <div class="form-group">
                    <label>Ваше имя</label>
                    <input type="text" id="helpName" placeholder="Иван Иванов">
                </div>
                <div class="form-group">
                    <label>Телефон</label>
                    <input type="tel" id="helpPhone" placeholder="+7 (999) 999-99-99">
                </div>
                <div class="form-group">
                    <label>Возраст и рост ребёнка</label>
                    <input type="text" id="helpInfo" placeholder="Например: 10 лет, рост 140 см">
                </div>
                <button class="btn btn-primary" style="width: 100%;" onclick="submitHelp()">Заказать консультацию</button>
            </div>
        </div>
    </div>

    <!-- Cart -->
    <div class="cart" id="cart">
        <div class="cart-header">
            <h3 class="cart-title">Корзина</h3>
            <button class="nav-btn" onclick="toggleCart()" style="color: white;">✕</button>
        </div>
        <div class="cart-items" id="cartItems">
            <div class="cart-empty">
                <div class="cart-empty-icon">🛍️</div>
                <p>Ваша корзина пуста</p>
                <button class="btn btn-secondary mt-2" onclick="toggleCart(); navigate('catalog');">Перейти в каталог</button>
            </div>
        </div>
        <div class="cart-footer" id="cartFooter" style="display: none;">
            <div class="cart-total">
                <span>Итого:</span>
                <span id="cartTotal">0 ₽</span>
            </div>
            <div class="cart-actions">
                <button class="btn btn-primary" style="width: 100%;">Оформить заказ</button>
                <button class="btn-continue" onclick="toggleCart(); navigate('catalog');">Продолжить покупки</button>
            </div>
        </div>
    </div>

    <!-- Footer -->
    <footer>
        <div class="footer-grid">
            <div class="footer-section">
                <h4>О компании</h4>
                <p>Mercí — премиальная школьная форма с безупречным вкусом</p>
                <p>© 2024 Mercí</p>
            </div>
            <div class="footer-section">
                <h4>Покупателям</h4>
                <a href="#" onclick="navigate('catalog'); return false;">Каталог</a>
                <a href="#" onclick="navigate('calculator'); return false;">Калькулятор</a>
                <a href="#" onclick="navigate('sizes'); return false;">Таблица размеров</a>
                <a href="#">Доставка</a>
                <a href="#">Оплата</a>
            </div>
            <div class="footer-section">
                <h4>Услуги</h4>
                <a href="#">Индивидуальный пошив</a>
                <a href="#">Выездная примерка</a>
                <a href="#">Консультация</a>
                <a href="#">Для школ</a>
            </div>
            <div class="footer-section">
                <h4>Контакты</h4>
                <p>📍 Москва, ул. Тверская, 15</p>
                <p>📞 +7 (495) 123-45-67</p>
                <p>✉️ info@merci-uniform.ru</p>
            </div>
        </div>
        <div class="footer-bottom">
            <p>Создано с любовью к деталям</p>
        </div>
    </footer>

    <script>
        // Data
        const products = [
            { id: 1, name: 'Пиджак "Классик"', category: 'boys', price: 11900, icon: '🧥', badge: 'HIT' },
            { id: 2, name: 'Брюки классические', category: 'boys', price: 7500, icon: '👖', badge: '' },
            { id: 3, name: 'Рубашка премиум', category: 'boys', price: 5600, icon: '👔', badge: '' },
            { id: 4, name: 'Жилет элегантный', category: 'boys', price: 6900, icon: '🦺', badge: '' },
            { id: 5, name: 'Галстук шёлковый', category: 'accessories', price: 2400, icon: '👔', badge: '' },
            { id: 6, name: 'Платье "Милана"', category: 'girls', price: 14900, icon: '👗', badge: 'NEW' },
            { id: 7, name: 'Сарафан школьный', category: 'girls', price: 12500, icon: '👗', badge: '' },
            { id: 8, name: 'Блузка белая', category: 'girls', price: 5200, icon: '👚', badge: '' },
            { id: 9, name: 'Юбка-плиссе', category: 'girls', price: 6900, icon: '👗', badge: '' },
            { id: 10, name: 'Жилет для девочки', category: 'girls', price: 6900, icon: '🦺', badge: '' },
            { id: 11, name: 'Бабочка атласная', category: 'accessories', price: 1900, icon: '🎀', badge: '' },
            { id: 12, name: 'Спортивный костюм', category: 'sport', price: 9900, icon: '⚽', badge: '' },
            { id: 13, name: 'Ремень кожаный', category: 'accessories', price: 2900, icon: '👜', badge: '' },
            { id: 14, name: 'Кардиган', category: 'girls', price: 8900, icon: '🧥', badge: '' },
            { id: 15, name: 'Костюм спортивный премиум', category: 'sport', price: 11900, icon: '⚽', badge: 'NEW' }
        ];

        let cart = [];
        let currentFilter = 'all';
        let currentPriceFilter = 'all';
        let qty = 1;
        let toastTimeout = null;
        let reviewsInterval;
        let reviewsPaused = false;

        // Init
        window.addEventListener('load', () => {
            setTimeout(() => {
                document.getElementById('loader').classList.add('hide');
            }, 1500);
            
            renderProducts('all');
            initReviewsSlider();
            initScrollObserver();
            initStatsCounter();
            
            // Check URL params for filter
            const urlParams = new URLSearchParams(window.location.search);
            const filter = urlParams.get('filter');
            if (filter) {
                setTimeout(() => filterProducts(filter), 100);
            }
        });

        // Navigation
        function navigate(page, filter = null) {
            document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
            document.getElementById(page).classList.add('active');
            
            document.querySelectorAll('.nav-link, .mobile-link').forEach(l => {
                l.classList.remove('active');
                const text = l.textContent.toLowerCase();
                if ((page === 'home' && text.includes('главная')) ||
                    (page === 'catalog' && text.includes('каталог')) ||
                    (page === 'calculator' && text.includes('калькулятор')) ||
                    (page === 'sizes' && text.includes('размеры')) ||
                    (page === 'about' && text.includes('бренде')) ||
                    (page === 'contacts' && text.includes('контакты'))) {
                    l.classList.add('active');
                }
            });

            window.scrollTo(0, 0);

            if (page === 'catalog' && filter) {
                setTimeout(() => filterProducts(filter), 100);
            } else if (page === 'catalog') {
                renderProducts(currentFilter);
            }
            
            if (page === 'home') {
                setTimeout(initStatsCounter, 500);
            }
        }

        // Mobile Menu
        function toggleMobileMenu() {
            document.getElementById('mobileMenu').classList.toggle('active');
            document.getElementById('overlay').classList.toggle('active');
        }

        // Header Scroll
        window.addEventListener('scroll', () => {
            const header = document.getElementById('header');
            if (window.scrollY > 50) {
                header.classList.add('scrolled');
            } else {
                header.classList.remove('scrolled');
            }
        });

        // Products
        function renderProducts(filter) {
            currentFilter = filter;
            const grid = document.getElementById('productsGrid');
            
            let filtered = filter === 'all' ? products : products.filter(p => p.category === filter);
            
            if (currentPriceFilter !== 'all') {
                const [min, max] = currentPriceFilter.split('-').map(v => v.replace('+', ''));
                filtered = filtered.filter(p => {
                    if (max) {
                        return p.price >= parseInt(min) && p.price <= parseInt(max);
                    } else {
                        return p.price >= parseInt(min);
                    }
                });
            }
            
            document.querySelectorAll('.filter-btn').forEach(btn => {
                btn.classList.remove('active');
                const text = btn.textContent.toLowerCase();
                if ((filter === 'all' && text.includes('всё')) ||
                    (filter === 'girls' && text.includes('девочек')) ||
                    (filter === 'boys' && text.includes('мальчиков')) ||
                    (filter === 'sport' && text.includes('спортивная')) ||
                    (filter === 'accessories' && text.includes('аксессуары'))) {
                    btn.classList.add('active');
                }
            });

            grid.innerHTML = filtered.map((p, index) => `
                <div class="product" style="transition-delay: ${index * 0.05}s" onclick="showProduct(${p.id})">
                    <div class="product-img">
                        ${p.badge ? `<div class="product-badge">${p.badge}</div>` : ''}
                        <button class="product-heart" onclick="event.stopPropagation()">♡</button>
                        ${p.icon}
                    </div>
                    <div class="product-info">
                        <div class="product-category">${getCategory(p.category)}</div>
                        <h3 class="product-name">${p.name}</h3>
                        <div class="product-price">${p.price.toLocaleString()} ₽</div>
                        <div class="product-actions">
                            <button class="btn btn-primary" style="flex: 1;" onclick="event.stopPropagation(); addToCart(${p.id})">В корзину</button>
                        </div>
                    </div>
                </div>
            `).join('');
            
            // Re-initialize observer for new elements
            setTimeout(initScrollObserver, 100);
        }

        function filterProducts(filter) {
            renderProducts(filter);
        }

        function filterByPrice() {
            currentPriceFilter = document.getElementById('priceFilter').value;
            renderProducts(currentFilter);
        }

        function getCategory(cat) {
            const map = {
                girls: 'Для девочек',
                boys: 'Для мальчиков',
                sport: 'Спортивная',
                accessories: 'Аксессуары'
            };
            return map[cat];
        }

        // Product Modal
        function showProduct(id) {
            const p = products.find(pr => pr.id === id);
            qty = 1;
            
            document.getElementById('modalContent').innerHTML = `
                <div>
                    <div class="modal-img">${p.icon}</div>
                </div>
                <div class="modal-info">
                    <div class="product-category">${getCategory(p.category)}</div>
                    <h2>${p.name}</h2>
                    <div class="modal-price">${p.price.toLocaleString()} ₽</div>
                    <p class="modal-desc">Премиальное изделие из натуральных тканей европейского производства. Элегантный дизайн, безупречная посадка, долговечность.</p>
                    
                    <div class="size-selector">
                        <label class="selector-label">Размер:</label>
                        <div class="sizes">
                            <button class="size-btn">122</button>
                            <button class="size-btn">128</button>
                            <button class="size-btn active">134</button>
                            <button class="size-btn">140</button>
                            <button class="size-btn">146</button>
                            <button class="size-btn">152</button>
                        </div>
                    </div>

                    <div class="color-selector">
                        <label class="selector-label">Цвет:</label>
                        <div class="colors">
                            <button class="color-btn active" style="background: #1C1C1C;"></button>
                            <button class="color-btn" style="background: #6B2737;"></button>
                            <button class="color-btn" style="background: #1A2A5F;"></button>
                            <button class="color-btn" style="background: #4A3728;"></button>
                        </div>
                    </div>

                    <div class="add-cart">
                        <div class="qty">
                            <button class="qty-btn" onclick="changeQty(-1)">−</button>
                            <div class="qty-num" id="modalQty">1</div>
                            <button class="qty-btn" onclick="changeQty(1)">+</button>
                        </div>
                        <button class="btn btn-primary" style="flex: 1;" onclick="addToCart(${p.id}, qty); closeModal();">Добавить в корзину</button>
                    </div>
                </div>
            `;
            
            document.getElementById('modal').classList.add('active');
            document.body.style.overflow = 'hidden';

            setTimeout(() => {
                document.querySelectorAll('.size-btn').forEach(btn => {
                    btn.onclick = function() {
                        document.querySelectorAll('.size-btn').forEach(b => b.classList.remove('active'));
                        this.classList.add('active');
                    };
                });
                document.querySelectorAll('.color-btn').forEach(btn => {
                    btn.onclick = function() {
                        document.querySelectorAll('.color-btn').forEach(b => b.classList.remove('active'));
                        this.classList.add('active');
                    };
                });
            }, 100);
        }

        function closeModal() {
            document.getElementById('modal').classList.remove('active');
            document.body.style.overflow = '';
        }

        function changeQty(delta) {
            qty = Math.max(1, qty + delta);
            document.getElementById('modalQty').textContent = qty;
        }

        // Cart
        function addToCart(id, quantity = 1) {
            const p = products.find(pr => pr.id === id);
            const existing = cart.find(c => c.id === id);
            
            if (existing) {
                existing.quantity += quantity;
            } else {
                cart.push({ ...p, quantity });
            }
            
            updateCart();
            alert('Товар добавлен в корзину!');
        }

        function updateCart() {
            const items = document.getElementById('cartItems');
            const footer = document.getElementById('cartFooter');
            const badge = document.getElementById('cartBadge');
            const total = document.getElementById('cartTotal');
            
            const count = cart.reduce((sum, c) => sum + c.quantity, 0);
            const sum = cart.reduce((s, c) => s + (c.price * c.quantity), 0);
            
            badge.textContent = count;
            badge.style.display = count > 0 ? 'flex' : 'none';
            
            total.textContent = sum.toLocaleString() + ' ₽';
            
            if (cart.length === 0) {
                items.innerHTML = `
                    <div class="cart-empty">
                        <div class="cart-empty-icon">🛍️</div>
                        <p>Ваша корзина пуста</p>
                        <button class="btn btn-secondary mt-2" onclick="toggleCart(); navigate('catalog');">Перейти в каталог</button>
                    </div>
                `;
                footer.style.display = 'none';
                return;
            }
            
            footer.style.display = 'block';
            items.innerHTML = cart.map(c => `
                <div class="cart-item">
                    <div class="cart-item-img">${c.icon}</div>
                    <div class="cart-item-info">
                        <div class="cart-item-name">${c.name}</div>
                        <div class="cart-item-price">${c.price.toLocaleString()} ₽</div>
                        <div class="cart-item-controls">
                            <button class="cart-qty-btn" onclick="changeCartQty(${c.id}, -1)">−</button>
                            <span>${c.quantity}</span>
                            <button class="cart-qty-btn" onclick="changeCartQty(${c.id}, 1)">+</button>
                            <button class="cart-remove" onclick="removeFromCart(${c.id})">🗑️</button>
                        </div>
                    </div>
                </div>
            `).join('');
        }

        function changeCartQty(id, delta) {
            const item = cart.find(c => c.id === id);
            if (item) {
                item.quantity += delta;
                if (item.quantity <= 0) {
                    removeFromCart(id);
                } else {
                    updateCart();
                }
            }
        }

        function removeFromCart(id) {
            cart = cart.filter(c => c.id !== id);
            updateCart();
        }

        function toggleCart() {
            document.getElementById('cart').classList.toggle('active');
            if (document.getElementById('cart').classList.contains('active')) {
                document.body.style.overflow = 'hidden';
            } else {
                document.body.style.overflow = '';
            }
        }

        // Reviews Slider
        function initReviewsSlider() {
            const track = document.getElementById('reviewsTrack');
            const dotsContainer = document.getElementById('reviewsDots');
            const reviews = track.querySelectorAll('.review');
            
            // Create dots
            reviews.forEach((_, index) => {
                const dot = document.createElement('div');
                dot.className = 'review-dot' + (index === 0 ? ' active' : '');
                dot.onclick = () => scrollToReview(index);
                dotsContainer.appendChild(dot);
            });

            // Auto scroll
            startReviewsAutoplay();

            // Pause on interaction
            track.addEventListener('scroll', () => {
                const scrollLeft = track.scrollLeft;
                const reviewWidth = reviews[0].offsetWidth + 32;
                const currentIndex = Math.round(scrollLeft / reviewWidth);
                
                document.querySelectorAll('.review-dot').forEach((dot, index) => {
                    dot.classList.toggle('active', index === currentIndex);
                });
            });

            track.addEventListener('mouseenter', () => {
                reviewsPaused = true;
                clearInterval(reviewsInterval);
            });

            track.addEventListener('mouseleave', () => {
                reviewsPaused = false;
                startReviewsAutoplay();
            });
        }

        function startReviewsAutoplay() {
            if (reviewsPaused) return;
            
            clearInterval(reviewsInterval);
            reviewsInterval = setInterval(() => {
                const track = document.getElementById('reviewsTrack');
                const reviews = track.querySelectorAll('.review');
                const reviewWidth = reviews[0].offsetWidth + 32;
                const currentScroll = track.scrollLeft;
                const maxScroll = track.scrollWidth - track.clientWidth;
                
                if (currentScroll >= maxScroll - 10) {
                    scrollToReview(0);
                } else {
                    const currentIndex = Math.round(currentScroll / reviewWidth);
                    scrollToReview(currentIndex + 1);
                }
            }, 5000);
        }

        function scrollToReview(index) {
            const track = document.getElementById('reviewsTrack');
            const reviews = track.querySelectorAll('.review');
            const reviewWidth = reviews[0].offsetWidth + 32;
            track.scrollTo({ left: reviewWidth * index, behavior: 'smooth' });
        }

        // Calculator
        function calculateTotal() {
            const gender = document.querySelector('input[name="gender"]:checked').value;
            const checkboxes = document.querySelectorAll('#calcItems input[type="checkbox"]:checked');
            
            // Toggle items based on gender
            document.getElementById('itemTrousers').style.display = gender === 'boy' ? 'flex' : 'none';
            document.getElementById('itemSkirt').style.display = gender === 'girl' ? 'flex' : 'none';
            document.getElementById('itemShirt').style.display = gender === 'boy' ? 'flex' : 'none';
            document.getElementById('itemBlouse').style.display = gender === 'girl' ? 'flex' : 'none';
            
            // Calculate total
            let total = 0;
            const items = [];
            
            checkboxes.forEach(cb => {
                // Skip hidden items
                if (cb.closest('.checkbox-item').style.display === 'none') return;
                
                total += parseInt(cb.value);
                items.push(cb.dataset.name);
            });
            
            document.getElementById('calcTotalPrice').textContent = total.toLocaleString() + ' ₽';
            
            // Store for order
            window.calcOrderItems = items;
            window.calcOrderTotal = total;
        }

        function openOrderModal() {
            if (!window.calcOrderItems || window.calcOrderItems.length === 0) {
                alert('Пожалуйста, выберите хотя бы один предмет');
                return;
            }
            
            document.getElementById('orderItems').value = window.calcOrderItems.join(', ');
            document.getElementById('orderTotal').value = window.calcOrderTotal.toLocaleString() + ' ₽';
            document.getElementById('orderModal').classList.add('active');
        }

        function closeOrderModal() {
            document.getElementById('orderModal').classList.remove('active');
        }

        function submitOrder() {
            const name = document.getElementById('orderName').value;
            const phone = document.getElementById('orderPhone').value;
            
            if (!name || !phone) {
                alert('Пожалуйста, заполните обязательные поля');
                return;
            }
            
            alert('Спасибо за заказ! Мы свяжемся с вами в ближайшее время.');
            closeOrderModal();
            
            // Reset calculator
            document.querySelectorAll('#calcItems input[type="checkbox"]').forEach(cb => cb.checked = false);
            calculateTotal();
        }

        // Size Tables
        function switchSizeTab(tab) {
            document.querySelectorAll('.size-tab').forEach(t => t.classList.remove('active'));
            event.target.classList.add('active');
            
            document.getElementById('boysTable').style.display = tab === 'boys' ? 'block' : 'none';
            document.getElementById('girlsTable').style.display = tab === 'girls' ? 'block' : 'none';
        }

        function openHelpModal() {
            document.getElementById('helpModal').classList.add('active');
        }

        function closeHelpModal() {
            document.getElementById('helpModal').classList.remove('active');
        }

        function submitHelp() {
            const name = document.getElementById('helpName').value;
            const phone = document.getElementById('helpPhone').value;
            
            if (!name || !phone) {
                alert('Пожалуйста, заполните контактные данные');
                return;
            }
            
            alert('Заявка отправлена! Наш стилист свяжется с вами в ближайшее время.');
            closeHelpModal();
        }

        // Stats Counter Animation
        function initStatsCounter() {
            const stats = document.querySelectorAll('.stat-number');
            
            const observer = new IntersectionObserver((entries) => {
                entries.forEach(entry => {
                    if (entry.isIntersecting) {
                        const target = parseInt(entry.target.dataset.target);
                        animateCounter(entry.target, target);
                        observer.unobserve(entry.target);
                    }
                });
            }, { threshold: 0.5 });
            
            stats.forEach(stat => observer.observe(stat));
        }

        function animateCounter(element, target) {
            const duration = 2000;
            const start = 0;
            const increment = target / (duration / 16);
            let current = start;
            
            const timer = setInterval(() => {
                current += increment;
                if (current >= target) {
                    current = target;
                    clearInterval(timer);
                }
                
                if (target >= 1000) {
                    element.textContent = Math.floor(current).toLocaleString() + '+';
                } else {
                    element.textContent = Math.floor(current) + '+';
                }
            }, 16);
        }

        // Scroll Observer for fade-in animations
        function initScrollObserver() {
            const observer = new IntersectionObserver((entries) => {
                entries.forEach(entry => {
                    if (entry.isIntersecting) {
                        entry.target.classList.add('visible');
                        observer.unobserve(entry.target);
                    }
                });
            }, {
                threshold: 0.1,
                rootMargin: '0px 0px -50px 0px'
            });

            document.querySelectorAll('.feature, .collection, .product, .review, .stat-item').forEach(el => {
                observer.observe(el);
            });
        }

        // Close modals on outside click
        window.onclick = function(e) {
            if (e.target.id === 'modal') closeModal();
            if (e.target.id === 'orderModal') closeOrderModal();
            if (e.target.id === 'helpModal') closeHelpModal();
        };
    </script>
</body>
</html>
