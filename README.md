<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0, user-scalable=yes">
    <title>Mercí — Премиальная школьная форма</title>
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
            --cream: #FAF8F5;
            --dark: #1C1C1C;
            --gold: #C9A961;
            --light-gold: #E8D7B0;
            --gray: #8A8A8A;
            --border: #E5E0D8;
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
            background: rgba(250, 248, 245, 0.95);
            backdrop-filter: blur(10px);
            z-index: 1000;
            border-bottom: 1px solid var(--border);
            transition: all 0.3s;
        }

        header.scrolled {
            box-shadow: 0 4px 20px rgba(0, 0, 0, 0.05);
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
        }

        .nav-menu a::after {
            content: '';
            position: absolute;
            bottom: -5px;
            left: 0;
            width: 0;
            height: 2px;
            background: var(--burgundy);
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
            transition: color 0.3s;
            position: relative;
        }

        .nav-btn:hover {
            color: var(--burgundy);
        }

        .cart-badge {
            position: absolute;
            top: -8px;
            right: -8px;
            background: var(--burgundy);
            color: white;
            font-size: 0.7rem;
            padding: 2px 6px;
            border-radius: 10px;
            font-weight: 700;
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

        /* Search Modal */
        .search-modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.8);
            z-index: 3500;
            align-items: flex-start;
            justify-content: center;
            padding-top: 100px;
        }

        .search-modal.active {
            display: flex;
        }

        .search-box {
            background: white;
            width: 90%;
            max-width: 600px;
            padding: 2rem;
            animation: slideDown 0.3s;
        }

        @keyframes slideDown {
            from {
                opacity: 0;
                transform: translateY(-50px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .search-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 1.5rem;
        }

        .search-header h3 {
            color: var(--burgundy);
            font-size: 1.8rem;
        }

        .search-close {
            background: none;
            border: none;
            font-size: 2rem;
            color: var(--burgundy);
            cursor: pointer;
        }

        .search-input {
            width: 100%;
            padding: 1rem 1.5rem;
            border: 2px solid var(--border);
            font-size: 1.1rem;
            font-family: 'Inter', sans-serif;
            transition: border-color 0.3s;
        }

        .search-input:focus {
            outline: none;
            border-color: var(--burgundy);
        }

        .search-results {
            margin-top: 1.5rem;
            max-height: 400px;
            overflow-y: auto;
        }

        .search-item {
            display: flex;
            gap: 1rem;
            padding: 1rem;
            border-bottom: 1px solid var(--border);
            cursor: pointer;
            transition: background 0.3s;
        }

        .search-item:hover {
            background: var(--cream);
        }

        .search-item-img {
            width: 80px;
            height: 80px;
            background: var(--cream);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 2.5rem;
            flex-shrink: 0;
        }

        .search-item-info h4 {
            color: var(--burgundy);
            margin-bottom: 0.5rem;
        }

        .search-item-price {
            font-weight: 700;
            color: var(--burgundy);
            font-size: 1.2rem;
        }

        .search-empty {
            text-align: center;
            padding: 2rem;
            color: var(--gray);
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
            transition: color 0.3s;
        }

        .mobile-links a:hover,
        .mobile-links a.active {
            color: var(--burgundy);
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
            from {
                opacity: 0;
                transform: translateY(20px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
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
            from {
                opacity: 0;
                transform: translateY(40px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .hero-badge {
            display: inline-block;
            padding: 0.5rem 1.5rem;
            border: 1px solid rgba(255, 255, 255, 0.3);
            color: var(--light-gold);
            font-size: 0.85rem;
            letter-spacing: 2px;
            text-transform: uppercase;
            margin-bottom: 2rem;
        }

        .hero h1 {
            font-size: clamp(3rem, 8vw, 6rem);
            color: white;
            margin-bottom: 1.5rem;
            font-weight: 900;
        }

        .hero-subtitle {
            font-size: clamp(1.1rem, 3vw, 1.6rem);
            color: var(--light-gold);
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
        }

        .btn-primary {
            background: var(--gold);
            color: var(--dark);
        }

        .btn-primary:hover {
            background: var(--light-gold);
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

        .btn-small {
            padding: 0.8rem 1.5rem;
            font-size: 0.85rem;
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
        }

        .section-title {
            font-size: clamp(2.5rem, 5vw, 4rem);
            color: var(--burgundy);
            margin-bottom: 1rem;
        }

        .section-subtitle {
            font-size: 1.1rem;
            color: var(--gray);
            max-width: 600px;
            margin: 0 auto;
        }

        /* Carousel */
        .carousel {
            position: relative;
            overflow: hidden;
            margin: 0 auto;
        }

        .carousel-container {
            display: flex;
            transition: transform 0.5s ease-in-out;
        }

        .carousel-slide {
            min-width: 100%;
            display: flex;
            gap: 2rem;
            padding: 0 1rem;
        }

        .carousel-item {
            flex: 1;
            background: white;
            border: 1px solid var(--border);
            overflow: hidden;
            cursor: pointer;
            transition: all 0.3s;
            min-width: 280px;
        }

        .carousel-item:hover {
            transform: translateY(-10px);
            box-shadow: 0 20px 40px rgba(0, 0, 0, 0.1);
            border-color: var(--gold);
        }

        .carousel-item-img {
            width: 100%;
            height: 300px;
            background: linear-gradient(135deg, var(--cream), #F0EBE3);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 5rem;
        }

        .carousel-item-info {
            padding: 2rem;
        }

        .carousel-item-category {
            font-size: 0.85rem;
            color: var(--burgundy);
            text-transform: uppercase;
            letter-spacing: 1px;
            margin-bottom: 0.5rem;
        }

        .carousel-item-name {
            font-size: 1.3rem;
            color: var(--dark);
            margin-bottom: 1rem;
            font-family: 'Playfair Display', serif;
        }

        .carousel-item-price {
            font-size: 1.8rem;
            font-weight: 700;
            color: var(--burgundy);
            font-family: 'Playfair Display', serif;
            margin-bottom: 1rem;
        }

        .carousel-arrows {
            position: absolute;
            top: 50%;
            left: 0;
            right: 0;
            transform: translateY(-50%);
            display: flex;
            justify-content: space-between;
            pointer-events: none;
        }

        .carousel-arrow {
            width: 50px;
            height: 50px;
            background: white;
            border: 2px solid var(--burgundy);
            color: var(--burgundy);
            font-size: 1.5rem;
            cursor: pointer;
            transition: all 0.3s;
            pointer-events: all;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .carousel-arrow:hover {
            background: var(--burgundy);
            color: white;
        }

        .carousel-dots {
            display: flex;
            justify-content: center;
            gap: 1rem;
            margin-top: 2rem;
        }

        .carousel-dot {
            width: 12px;
            height: 12px;
            background: var(--border);
            border-radius: 50%;
            cursor: pointer;
            transition: all 0.3s;
        }

        .carousel-dot.active {
            background: var(--burgundy);
            transform: scale(1.3);
        }

        /* Reviews Carousel */
        .reviews-carousel {
            position: relative;
            overflow: hidden;
            max-width: 1200px;
            margin: 0 auto;
        }

        .reviews-container {
            display: flex;
            transition: transform 0.5s ease-in-out;
        }

        .review-slide {
            min-width: 100%;
            display: flex;
            justify-content: center;
            padding: 0 2rem;
        }

        .review {
            width: 100%;
            max-width: 800px;
            background: white;
            padding: 3rem;
            border: 1px solid var(--border);
        }

        .review-stars {
            color: var(--gold);
            font-size: 1.3rem;
            margin-bottom: 1.5rem;
        }

        .review-text {
            font-style: italic;
            line-height: 1.9;
            color: var(--dark);
            margin-bottom: 2rem;
            font-size: 1.1rem;
        }

        .review-author {
            display: flex;
            gap: 1.5rem;
            align-items: center;
        }

        .review-avatar {
            width: 70px;
            height: 70px;
            background: var(--burgundy);
            color: white;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: 700;
            font-size: 1.5rem;
            flex-shrink: 0;
        }

        .review-name {
            font-weight: 600;
            color: var(--burgundy);
            font-size: 1.2rem;
        }

        .review-location {
            color: var(--gray);
            font-size: 1rem;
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
        }

        .feature:hover {
            transform: translateY(-10px);
            box-shadow: 0 20px 40px rgba(0, 0, 0, 0.08);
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
            background: var(--burgundy);
            color: white;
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
        }

        .product:hover {
            transform: translateY(-10px);
            box-shadow: 0 20px 40px rgba(0, 0, 0, 0.1);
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
            background: var(--burgundy);
            color: white;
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
        }

        .product-heart:hover {
            transform: scale(1.1);
        }

        .product-heart.active {
            background: var(--gold);
            color: white;
        }

        .product-info {
            padding: 2rem;
        }

        .product-category {
            font-size: 0.85rem;
            color: var(--burgundy);
            text-transform: uppercase;
            letter-spacing: 1px;
            margin-bottom: 0.5rem;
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

        .no-results {
            text-align: center;
            padding: 4rem 2rem;
            color: var(--gray);
        }

        .no-results-icon {
            font-size: 5rem;
            margin-bottom: 1rem;
            opacity: 0.3;
        }

        .no-results h3 {
            font-size: 2rem;
            color: var(--burgundy);
            margin-bottom: 1rem;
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
        }

        @keyframes modalIn {
            from {
                opacity: 0;
                transform: scale(0.9);
            }
            to {
                opacity: 1;
                transform: scale(1);
            }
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
            background: var(--burgundy);
            color: white;
            border-color: var(--burgundy);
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
            box-shadow: -5px 0 20px rgba(0, 0, 0, 0.1);
            transition: right 0.4s;
            display: flex;
            flex-direction: column;
        }

        .cart.active {
            right: 0;
        }

        .cart-header {
            padding: 2rem;
            border-bottom: 1px solid var(--border);
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .cart-title {
            font-size: 1.8rem;
            color: var(--burgundy);
        }

        .cart-items {
            flex: 1;
            overflow-y: auto;
            padding: 2rem;
        }

        .cart-empty {
            text-align: center;
            padding: 3rem;
            color: var(--gray);
        }

        .cart-item {
            display: flex;
            gap: 1.5rem;
            padding: 1.5rem 0;
            border-bottom: 1px solid var(--border);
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
        }

        .cart-item-info {
            flex: 1;
        }

        .cart-item-name {
            font-weight: 600;
            margin-bottom: 0.5rem;
        }

        .cart-item-price {
            color: var(--burgundy);
            font-weight: 700;
            font-size: 1.2rem;
            margin-bottom: 1rem;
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
            border: none;
            cursor: pointer;
            font-weight: 700;
            transition: all 0.3s;
        }

        .cart-qty-btn:hover {
            background: var(--burgundy);
            color: white;
        }

        .cart-remove {
            margin-left: auto;
            background: none;
            border: none;
            color: var(--burgundy);
            cursor: pointer;
            font-size: 1.2rem;
        }

        .cart-footer {
            padding: 2rem;
            border-top: 2px solid var(--burgundy);
        }

        .cart-total {
            display: flex;
            justify-content: space-between;
            font-size: 1.5rem;
            font-weight: 700;
            margin-bottom: 1.5rem;
            color: var(--burgundy);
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

            .cart {
                max-width: 100%;
            }

            .search-box {
                width: 95%;
                padding: 1.5rem;
            }

            .carousel-slide {
                flex-direction: column;
            }

            .carousel-arrows {
                display: none;
            }

            .review-slide {
                padding: 0 1rem;
            }

            .review {
                padding: 2rem;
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
                <li><a class="nav-link" onclick="navigate('favorites')">Избранное</a></li>
                <li><a class="nav-link" onclick="navigate('about')">О бренде</a></li>
                <li><a class="nav-link" onclick="navigate('contacts')">Контакты</a></li>
            </ul>
            <div class="nav-icons">
                <button class="nav-btn" onclick="openSearch()">🔍</button>
                <button class="nav-btn" onclick="navigate('favorites')">
                    ♡
                    <span class="cart-badge" id="favoritesBadge" style="display: none;">0</span>
                </button>
                <button class="nav-btn" onclick="toggleCart()">
                    🛍️
                    <span class="cart-badge" id="cartBadge" style="display: none;">0</span>
                </button>
            </div>
            <button class="burger" onclick="toggleMobileMenu()">
                <span></span>
                <span></span>
                <span></span>
            </button>
        </nav>
    </header>

    <!-- Search Modal -->
    <div class="search-modal" id="searchModal">
        <div class="search-box">
            <div class="search-header">
                <h3>Поиск товаров</h3>
                <button class="search-close" onclick="closeSearch()">✕</button>
            </div>
            <input type="text" class="search-input" id="searchInput" placeholder="Введите название товара..." oninput="performSearch()">
            <div class="search-results" id="searchResults"></div>
        </div>
    </div>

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
            <a class="mobile-link" onclick="navigate('favorites'); toggleMobileMenu();">Избранное</a>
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

        <!-- Хиты продаж Carousel -->
        <section class="section" style="background: white;">
            <div class="container">
                <div class="section-header">
                    <div class="section-badge">🔥 Популярное</div>
                    <h2 class="section-title">Хиты продаж</h2>
                    <p class="section-subtitle">Самые востребованные модели этого сезона</p>
                </div>
                <div class="carousel">
                    <div class="carousel-container" id="hitsCarousel"></div>
                    <div class="carousel-arrows">
                        <button class="carousel-arrow" onclick="moveCarousel('hits', -1)">‹</button>
                        <button class="carousel-arrow" onclick="moveCarousel('hits', 1)">›</button>
                    </div>
                </div>
                <div class="carousel-dots" id="hitsDots"></div>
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
                        <div class="collection-img">💃</div>
                        <div class="collection-info">
                            <h3>Для девочек</h3>
                            <p>Платья, сарафаны, блузы премиум-класса</p>
                            <div class="collection-link">Смотреть →</div>
                        </div>
                    </div>
                    <div class="collection" onclick="navigate('catalog', 'boys')">
                        <div class="collection-img">🎓</div>
                        <div class="collection-info">
                            <h3>Для мальчиков</h3>
                            <p>Костюмы, пиджаки, брюки классического стиля</p>
                            <div class="collection-link">Смотреть →</div>
                        </div>
                    </div>
                    <div class="collection" onclick="navigate('catalog', 'sport')">
                        <div class="collection-img">🏃</div>
                        <div class="collection-info">
                            <h3>Спортивная форма</h3>
                            <p>Комфорт и стиль для активных занятий</p>
                            <div class="collection-link">Смотреть →</div>
                        </div>
                    </div>
                    <div class="collection" onclick="navigate('catalog', 'accessories')">
                        <div class="collection-img">🎀</div>
                        <div class="collection-info">
                            <h3>Аксессуары</h3>
                            <p>Галстуки, бабочки, ремни премиум</p>
                            <div class="collection-link">Смотреть →</div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- Reviews Carousel -->
        <section class="section">
            <div class="container">
                <div class="section-header">
                    <div class="section-badge">Отзывы</div>
                    <h2 class="section-title">Что говорят клиенты</h2>
                    <p class="section-subtitle">Более 5000 довольных семей</p>
                </div>
                <div class="reviews-carousel">
                    <div class="reviews-container" id="reviewsCarousel"></div>
                    <div class="carousel-arrows">
                        <button class="carousel-arrow" onclick="moveCarousel('reviews', -1)">‹</button>
                        <button class="carousel-arrow" onclick="moveCarousel('reviews', 1)">›</button>
                    </div>
                </div>
                <div class="carousel-dots" id="reviewsDots"></div>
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
                </div>
                <div class="products" id="productsGrid"></div>
            </div>
        </div>
    </div>

    <!-- FAVORITES -->
    <div id="favorites" class="page">
        <div class="section" style="margin-top: 100px;">
            <div class="container">
                <div class="section-header">
                    <div class="section-badge">Избранное</div>
                    <h2 class="section-title">Ваши избранные товары</h2>
                    <p class="section-subtitle">Товары, которые вам понравились</p>
                </div>
                <div class="products" id="favoritesGrid"></div>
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
                        <p>Владикавказ, ул. Тверская, 15<br>ТЦ "Премьер", 3 этаж<br>Пн-Вс: 10:00 - 21:00</p>
                    </div>
                    <div class="feature">
                        <div class="feature-icon">📞</div>
                        <h3>Телефон</h3>
                        <p>+7 (919) 422-73-13<br><br>Звоните в любое время</p>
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

    <!-- Cart -->
    <div class="cart" id="cart">
        <div class="cart-header">
            <h3 class="cart-title">Корзина</h3>
            <button class="nav-btn" onclick="toggleCart()">✕</button>
        </div>
        <div class="cart-items" id="cartItems">
            <div class="cart-empty">Корзина пуста</div>
        </div>
        <div class="cart-footer">
            <div class="cart-total">
                <span>Итого:</span>
                <span id="cartTotal">0 ₽</span>
            </div>
            <button class="btn btn-primary" style="width: 100%;">Оформить заказ</button>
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
                <a href="#">Доставка</a>
                <a href="#">Оплата</a>
            </div>
            <div class="footer-section">
                <h4>Услуги</h4>
                <a href="#">Индивидуальный пошив</a>
                <a href="#">Выездная примерка</a>
                <a href="#">Для школ</a>
            </div>
            <div class="footer-section">
                <h4>Контакты</h4>
                <p>📍 Владикавказ, ул. Тверская, 15</p>
                <p>📞 +7 (919) 422-73-13</p>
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
            { id: 1, name: 'Платье "Классик"', category: 'girls', price: 14900, icon: '👰', badge: 'NEW' },
            { id: 2, name: 'Сарафан "Элегант"', category: 'girls', price: 12500, icon: '👗', badge: 'HIT' },
            { id: 3, name: 'Костюм "Премьер"', category: 'boys', price: 19900, icon: '🤵', badge: 'NEW' },
            { id: 4, name: 'Пиджак классический', category: 'boys', price: 11900, icon: '🧥', badge: '' },
            { id: 5, name: 'Юбка-плиссе', category: 'girls', price: 6900, icon: '💃', badge: '' },
            { id: 6, name: 'Брюки классические', category: 'boys', price: 7500, icon: '👔', badge: '' },
            { id: 7, name: 'Спортивный костюм', category: 'sport', price: 9900, icon: '🏃', badge: '' },
            { id: 8, name: 'Галстук шёлковый', category: 'accessories', price: 2400, icon: '🎀', badge: '' },
            { id: 9, name: 'Блузка белая', category: 'girls', price: 5200, icon: '👚', badge: '' },
            { id: 10, name: 'Жилет', category: 'boys', price: 6900, icon: '🦺', badge: 'HIT' },
            { id: 11, name: 'Рубашка премиум', category: 'boys', price: 5600, icon: '👕', badge: '' },
            { id: 12, name: 'Ремень кожаный', category: 'accessories', price: 2900, icon: '🎗️', badge: '' }
        ];

        const reviews = [
            {
                text: "Невероятное качество! Дочка носит форму уже второй год, выглядит как новая. Ткани приятные, швы идеальные. Премиальный уровень!",
                author: "Елена Морозова",
                location: "Владикавказ",
                avatar: "ЕМ"
            },
            {
                text: "Заказывали индивидуальный пошив. Результат превзошёл ожидания! Идеальная посадка, безупречное качество материалов.",
                author: "Анна Ковалёва",
                location: "Владикавказ",
                avatar: "АК"
            },
            {
                text: "Покупаем форму в Mercí третий год. Качество стабильно высокое, дети носят с удовольствием. Рекомендуем!",
                author: "Дмитрий Соколов",
                location: "Владикавказ",
                avatar: "ДС"
            },
            {
                text: "Форма просто восхитительная! Элегантный дизайн, премиальные материалы. Дочка чувствует себя настоящей леди!",
                author: "Мария Петрова",
                location: "Владикавказ",
                avatar: "МП"
            }
        ];

        let cart = [];
        let favorites = [];
        let qty = 1;
        let currentFilter = 'all';
        
        let hitsCurrentSlide = 0;
        let hitsAutoplay;
        let reviewsCurrentSlide = 0;
        let reviewsAutoplay;
        let reviewsManualTimeout;

        // Load from localStorage
        function loadData() {
            const savedCart = localStorage.getItem('merci_cart');
            const savedFavorites = localStorage.getItem('merci_favorites');
            
            if (savedCart) {
                cart = JSON.parse(savedCart);
            }
            if (savedFavorites) {
                favorites = JSON.parse(savedFavorites);
            }
            
            updateCart();
            updateFavoritesBadge();
        }

        // Save to localStorage
        function saveData() {
            localStorage.setItem('merci_cart', JSON.stringify(cart));
            localStorage.setItem('merci_favorites', JSON.stringify(favorites));
        }

        // Init
        window.addEventListener('load', () => {
            setTimeout(() => {
                document.getElementById('loader').classList.add('hide');
            }, 1500);
            loadData();
            renderProducts('all');
            initHitsCarousel();
            initReviewsCarousel();
        });

        // Carousels
        function initHitsCarousel() {
            const hitsProducts = [1, 2, 3, 4];
            const carousel = document.getElementById('hitsCarousel');
            const dots = document.getElementById('hitsDots');
            
            hitsProducts.forEach((id, index) => {
                const p = products.find(pr => pr.id === id);
                const slide = document.createElement('div');
                slide.className = 'carousel-slide';
                slide.innerHTML = `
                    <div class="carousel-item" onclick="showProduct(${p.id})">
                        <div class="carousel-item-img">${p.icon}</div>
                        <div class="carousel-item-info">
                            <div class="carousel-item-category">${getCategory(p.category)}</div>
                            <h3 class="carousel-item-name">${p.name}</h3>
                            <div class="carousel-item-price">${p.price.toLocaleString()} ₽</div>
                            <button class="btn btn-primary btn-small" onclick="event.stopPropagation(); addToCart(${p.id})">В корзину</button>
                        </div>
                    </div>
                `;
                carousel.appendChild(slide);

                const dot = document.createElement('div');
                dot.className = 'carousel-dot' + (index === 0 ? ' active' : '');
                dot.onclick = () => goToSlide('hits', index);
                dots.appendChild(dot);
            });

            startAutoplay('hits');
        }

        function initReviewsCarousel() {
            const carousel = document.getElementById('reviewsCarousel');
            const dots = document.getElementById('reviewsDots');
            
            reviews.forEach((review, index) => {
                const slide = document.createElement('div');
                slide.className = 'review-slide';
                slide.innerHTML = `
                    <div class="review">
                        <div class="review-stars">★★★★★</div>
                        <p class="review-text">"${review.text}"</p>
                        <div class="review-author">
                            <div class="review-avatar">${review.avatar}</div>
                            <div>
                                <div class="review-name">${review.author}</div>
                                <div class="review-location">${review.location}</div>
                            </div>
                        </div>
                    </div>
                `;
                carousel.appendChild(slide);

                const dot = document.createElement('div');
                dot.className = 'carousel-dot' + (index === 0 ? ' active' : '');
                dot.onclick = () => { goToSlide('reviews', index); pauseReviewsAutoplay(); };
                dots.appendChild(dot);
            });

            startAutoplay('reviews');
        }

        function moveCarousel(type, direction) {
            if (type === 'hits') {
                hitsCurrentSlide = (hitsCurrentSlide + direction + 4) % 4;
                updateCarousel('hits', hitsCurrentSlide);
            } else if (type === 'reviews') {
                reviewsCurrentSlide = (reviewsCurrentSlide + direction + 4) % 4;
                updateCarousel('reviews', reviewsCurrentSlide);
                pauseReviewsAutoplay();
            }
        }

        function goToSlide(type, index) {
            if (type === 'hits') {
                hitsCurrentSlide = index;
                updateCarousel('hits', index);
            } else if (type === 'reviews') {
                reviewsCurrentSlide = index;
                updateCarousel('reviews', index);
            }
        }

        function updateCarousel(type, index) {
            if (type === 'hits') {
                const container = document.getElementById('hitsCarousel');
                container.style.transform = `translateX(-${index * 100}%)`;
                
                document.querySelectorAll('#hitsDots .carousel-dot').forEach((dot, i) => {
                    dot.classList.toggle('active', i === index);
                });
            } else if (type === 'reviews') {
                const container = document.getElementById('reviewsCarousel');
                container.style.transform = `translateX(-${index * 100}%)`;
                
                document.querySelectorAll('#reviewsDots .carousel-dot').forEach((dot, i) => {
                    dot.classList.toggle('active', i === index);
                });
            }
        }

        function startAutoplay(type) {
            if (type === 'hits') {
                hitsAutoplay = setInterval(() => {
                    hitsCurrentSlide = (hitsCurrentSlide + 1) % 4;
                    updateCarousel('hits', hitsCurrentSlide);
                }, 5000);
            } else if (type === 'reviews') {
                reviewsAutoplay = setInterval(() => {
                    reviewsCurrentSlide = (reviewsCurrentSlide + 1) % 4;
                    updateCarousel('reviews', reviewsCurrentSlide);
                }, 6000);
            }
        }

        function pauseReviewsAutoplay() {
            clearInterval(reviewsAutoplay);
            clearTimeout(reviewsManualTimeout);
            reviewsManualTimeout = setTimeout(() => {
                startAutoplay('reviews');
            }, 10000);
        }

        // Touch support for carousels
        let touchStartX = 0;
        let touchEndX = 0;

        document.addEventListener('touchstart', e => {
            touchStartX = e.changedTouches[0].screenX;
        });

        document.addEventListener('touchend', e => {
            touchEndX = e.changedTouches[0].screenX;
            handleSwipe();
        });

        function handleSwipe() {
            const activeCarousel = document.elementFromPoint(touchStartX, window.innerHeight / 2);
            if (!activeCarousel) return;

            if (activeCarousel.closest('#hitsCarousel')) {
                if (touchEndX < touchStartX - 50) moveCarousel('hits', 1);
                if (touchEndX > touchStartX + 50) moveCarousel('hits', -1);
            } else if (activeCarousel.closest('#reviewsCarousel')) {
                if (touchEndX < touchStartX - 50) moveCarousel('reviews', 1);
                if (touchEndX > touchStartX + 50) moveCarousel('reviews', -1);
            }
        }

        // Navigation
        function navigate(page, filter = null) {
            document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
            document.getElementById(page).classList.add('active');
            
            document.querySelectorAll('.nav-link, .mobile-link').forEach(l => l.classList.remove('active'));
            document.querySelectorAll('.nav-link, .mobile-link').forEach(l => {
                if ((page === 'home' && l.textContent.includes('Главная')) ||
                    (page === 'catalog' && l.textContent.includes('Каталог')) ||
                    (page === 'favorites' && l.textContent.includes('Избранное')) ||
                    (page === 'about' && l.textContent.includes('бренде')) ||
                    (page === 'contacts' && l.textContent.includes('Контакты'))) {
                    l.classList.add('active');
                }
            });

            window.scrollTo(0, 0);

            if (page === 'catalog') {
                renderProducts(filter || 'all');
            } else if (page === 'favorites') {
                renderFavorites();
            }
        }

        // Mobile Menu
        function toggleMobileMenu() {
            document.getElementById('mobileMenu').classList.toggle('active');
            document.getElementById('overlay').classList.toggle('active');
        }

        // Header Scroll
        window.addEventListener('scroll', () => {
            if (window.scrollY > 50) {
                document.getElementById('header').classList.add('scrolled');
            } else {
                document.getElementById('header').classList.remove('scrolled');
            }
        });

        // Search Functions
        function openSearch() {
            document.getElementById('searchModal').classList.add('active');
            document.getElementById('searchInput').focus();
        }

        function closeSearch() {
            document.getElementById('searchModal').classList.remove('active');
            document.getElementById('searchInput').value = '';
            document.getElementById('searchResults').innerHTML = '';
        }

        function performSearch() {
            const query = document.getElementById('searchInput').value.toLowerCase().trim();
            const resultsDiv = document.getElementById('searchResults');
            
            if (query.length === 0) {
                resultsDiv.innerHTML = '';
                return;
            }

            const results = products.filter(p => p.name.toLowerCase().includes(query));
            
            if (results.length === 0) {
                resultsDiv.innerHTML = '<div class="search-empty">Ничего не найдено</div>';
                return;
            }

            resultsDiv.innerHTML = results.map(p => `
                <div class="search-item" onclick="showProductFromSearch(${p.id})">
                    <div class="search-item-img">${p.icon}</div>
                    <div class="search-item-info">
                        <h4>${p.name}</h4>
                        <div class="search-item-price">${p.price.toLocaleString()} ₽</div>
                    </div>
                </div>
            `).join('');
        }

        function showProductFromSearch(id) {
            closeSearch();
            showProduct(id);
        }

        // Favorites Functions
        function toggleFavorite(id, event) {
            event.stopPropagation();
            
            const index = favorites.indexOf(id);
            if (index > -1) {
                favorites.splice(index, 1);
            } else {
                favorites.push(id);
            }
            
            saveData();
            updateFavoritesBadge();
            
            const btn = event.currentTarget;
            btn.classList.toggle('active');
            
            if (document.getElementById('favorites').classList.contains('active')) {
                renderFavorites();
            }
        }

        function isFavorite(id) {
            return favorites.includes(id);
        }

        function updateFavoritesBadge() {
            const badge = document.getElementById('favoritesBadge');
            if (favorites.length > 0) {
                badge.style.display = 'flex';
                badge.textContent = favorites.length;
            } else {
                badge.style.display = 'none';
            }
        }

        function renderFavorites() {
            const grid = document.getElementById('favoritesGrid');
            
            if (favorites.length === 0) {
                grid.innerHTML = `
                    <div class="no-results">
                        <div class="no-results-icon">♡</div>
                        <h3>Нет избранных товаров</h3>
                        <p style="margin-bottom: 2rem;">Добавьте товары в избранное, нажав на ♡</p>
                        <button class="btn btn-primary" onclick="navigate('catalog')">Перейти в каталог</button>
                    </div>
                `;
                return;
            }

            const favoriteProducts = products.filter(p => favorites.includes(p.id));
            
            grid.innerHTML = favoriteProducts.map(p => `
                <div class="product" onclick="showProduct(${p.id})">
                    <div class="product-img">
                        ${p.badge ? `<div class="product-badge">${p.badge}</div>` : ''}
                        <button class="product-heart active" onclick="toggleFavorite(${p.id}, event)">♡</button>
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
        }

        // Products
        function renderProducts(filter) {
            currentFilter = filter;
            const grid = document.getElementById('productsGrid');
            const filtered = filter === 'all' ? products : products.filter(p => p.category === filter);
            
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

            grid.innerHTML = filtered.map(p => `
                <div class="product" onclick="showProduct(${p.id})">
                    <div class="product-img">
                        ${p.badge ? `<div class="product-badge">${p.badge}</div>` : ''}
                        <button class="product-heart ${isFavorite(p.id) ? 'active' : ''}" onclick="toggleFavorite(${p.id}, event)">♡</button>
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
        }

        function filterProducts(filter) {
            renderProducts(filter);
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
                            <button class="size-btn">XS</button>
                            <button class="size-btn active">S</button>
                            <button class="size-btn">M</button>
                            <button class="size-btn">L</button>
                            <button class="size-btn">XL</button>
                        </div>
                    </div>

                    <div class="color-selector">
                        <label class="selector-label">Цвет:</label>
                        <div class="colors">
                            <button class="color-btn active" style="background: #1C1C1C;"></button>
                            <button class="color-btn" style="background: #6B2737;"></button>
                            <button class="color-btn" style="background: #1A2A5F;"></button>
                        </div>
                    </div>

                    <div class="add-cart">
                        <div class="qty">
                            <button class="qty-btn" onclick="changeQty(-1)">−</button>
                            <div class="qty-num" id="qtyNum">1</div>
                            <button class="qty-btn" onclick="changeQty(1)">+</button>
                        </div>
                        <button class="btn btn-primary" style="flex: 1;" onclick="addToCart(${p.id}, qty); closeModal();">Добавить в корзину</button>
                    </div>
                </div>
            `;
            
            document.getElementById('modal').classList.add('active');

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
        }

        function changeQty(delta) {
            qty = Math.max(1, qty + delta);
            document.getElementById('qtyNum').textContent = qty;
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
            
            saveData();
            updateCart();
            alert('Товар добавлен в корзину!');
        }

        function updateCart() {
            const items = document.getElementById('cartItems');
            const badge = document.getElementById('cartBadge');
            const total = document.getElementById('cartTotal');
            
            const count = cart.reduce((sum, c) => sum + c.quantity, 0);
            const sum = cart.reduce((s, c) => s + (c.price * c.quantity), 0);
            
            if (count > 0) {
                badge.style.display = 'flex';
                badge.textContent = count;
            } else {
                badge.style.display = 'none';
            }
            
            total.textContent = sum.toLocaleString() + ' ₽';
            
            if (cart.length === 0) {
                items.innerHTML = '<div class="cart-empty">Корзина пуста</div>';
                return;
            }
            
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
                    saveData();
                    updateCart();
                }
            }
        }

        function removeFromCart(id) {
            cart = cart.filter(c => c.id !== id);
            saveData();
            updateCart();
        }

        function toggleCart() {
            document.getElementById('cart').classList.toggle('active');
        }

        // Close modals on outside click
        window.onclick = function(e) {
            if (e.target.id === 'modal') {
                closeModal();
            }
            if (e.target.id === 'searchModal') {
                closeSearch();
            }
        };

        // Keyboard shortcuts
        document.addEventListener('keydown', function(e) {
            if (e.key === 'Escape') {
                closeModal();
                closeSearch();
            }
        });
    </script>
</body>
</html>
