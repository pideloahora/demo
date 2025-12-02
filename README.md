<!doctype html>
<html lang="es">
 <head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Pedidos Express</title>
  <script src="/_sdk/element_sdk.js"></script>
  <style>
    body {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
      background: #f0f2f5;
      height: 100%;
      overflow-x: hidden;
    }

    * {
      box-sizing: border-box;
    }

    .app-container {
      width: 100%;
      min-height: 100%;
      background: #f0f2f5;
    }

    .bottom-nav {
      position: fixed;
      bottom: 0;
      left: 0;
      right: 0;
      background: white;
      box-shadow: 0 -4px 20px rgba(0,0,0,0.08);
      z-index: 1000;
      padding: 0 0 max(0px, env(safe-area-inset-bottom));
      border-radius: 24px 24px 0 0;
    }

    .bottom-nav-inner {
      max-width: 600px;
      margin: 0 auto;
      display: flex;
      justify-content: space-around;
      align-items: flex-end;
      position: relative;
      height: 70px;
    }

    .nav-tab {
      flex: 1;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 4px;
      padding: 12px 12px 8px 12px;
      border: none;
      background: transparent;
      color: #9ca3af;
      cursor: pointer;
      transition: all 0.4s cubic-bezier(0.34, 1.56, 0.64, 1);
      position: relative;
      z-index: 1;
    }

    .nav-tab-icon {
      font-size: 24px;
      transition: all 0.4s cubic-bezier(0.34, 1.56, 0.64, 1);
      position: relative;
      display: flex;
      align-items: center;
      justify-content: center;
      width: 48px;
      height: 48px;
      border-radius: 50%;
    }

    .nav-tab-label {
      font-size: 11px;
      font-weight: 700;
      transition: all 0.3s;
      opacity: 0;
      transform: translateY(10px);
    }

    .nav-tab:hover .nav-tab-icon {
      transform: translateY(-4px) scale(1.1);
    }

    .nav-tab.active {
      color: white;
    }

    .nav-tab.active .nav-tab-icon {
      background: linear-gradient(135deg, #DB5F2A 0%, #b34a1f 100%);
      transform: translateY(-8px) scale(1.15);
      box-shadow: 0 6px 20px rgba(219, 95, 42, 0.4);
    }

    .nav-tab.active .nav-tab-icon svg {
      filter: drop-shadow(0 2px 4px rgba(0,0,0,0.2));
    }

    .nav-tab.active .nav-tab-label {
      opacity: 1;
      transform: translateY(0);
      color: #DB5F2A;
      font-weight: 800;
    }

    .nav-tab.active::before {
      content: '';
      position: absolute;
      top: -10px;
      left: 50%;
      transform: translateX(-50%);
      width: 48px;
      height: 48px;
      background: transparent;
      border-radius: 50%;
      z-index: -1;
    }

    .top-header {
      position: fixed;
      top: 0;
      left: 0;
      right: 0;
      background: white;
      box-shadow: 0 2px 10px rgba(0,0,0,0.1);
      z-index: 999;
      padding: 10px 20px;
    }

    .header-content {
      max-width: 1200px;
      margin: 0 auto;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 16px;
    }

    .location-dropdown {
      position: relative;
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .location-button {
      display: flex;
      align-items: center;
      gap: 8px;
      padding: 8px 16px;
      background: #f0f2f5;
      border: 2px solid #e4e6eb;
      border-radius: 12px;
      cursor: pointer;
      transition: all 0.2s;
      font-size: 15px;
      font-weight: 600;
      color: #050505;
    }

    .location-button:hover {
      background: #e4e6eb;
      border-color: #DB5F2A;
    }

    .location-button.active {
      background: #ffe8e5;
      border-color: #DB5F2A;
    }

    .location-icon {
      font-size: 20px;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .location-text {
      display: flex;
      flex-direction: column;
      align-items: flex-start;
      gap: 2px;
    }

    .location-label {
      font-size: 11px;
      color: #65676b;
      font-weight: 600;
    }

    .location-selected {
      font-size: 15px;
      color: #050505;
      font-weight: 700;
    }

    .dropdown-arrow {
      font-size: 12px;
      transition: transform 0.3s;
    }

    .location-button.active .dropdown-arrow {
      transform: rotate(180deg);
    }

    .location-menu {
      position: absolute;
      top: calc(100% + 8px);
      right: 0;
      background: white;
      border-radius: 12px;
      box-shadow: 0 8px 24px rgba(0,0,0,0.15);
      padding: 8px;
      min-width: 200px;
      z-index: 1000;
      display: none;
      animation: slideDown 0.2s ease-out;
    }

    .location-menu.show {
      display: block;
    }

    @keyframes slideDown {
      from {
        opacity: 0;
        transform: translateY(-10px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }

    .location-menu-item {
      padding: 12px 16px;
      cursor: pointer;
      border-radius: 8px;
      transition: all 0.2s;
      font-size: 15px;
      font-weight: 600;
      color: #050505;
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .location-menu-item:hover {
      background: #f0f2f5;
    }

    .location-menu-item.selected {
      background: #ffe8e5;
      color: #DB5F2A;
    }

    .location-menu-item-icon {
      font-size: 18px;
    }

    .logo-section {
      display: flex;
      align-items: center;
      gap: 12px;
      flex-shrink: 0;
    }

    .logo-icon {
      width: 40px;
      height: 40px;
      background: linear-gradient(135deg, #DB5F2A 0%, #b34a1f 100%);
      border-radius: 10px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 24px;
      box-shadow: 0 4px 12px rgba(219, 95, 42, 0.3);
    }

    .logo-text h1 {
      margin: 0;
      font-size: 20px;
      font-weight: 800;
      background: linear-gradient(135deg, #DB5F2A 0%, #b34a1f 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      background-clip: text;
      letter-spacing: -0.5px;
      line-height: 1;
    }

    .logo-text p {
      margin: 2px 0 0 0;
      font-size: 10px;
      color: #65676b;
      font-weight: 600;
      line-height: 1;
    }

    .header-search-section {
      display: none;
    }

    .search-section {
      position: relative;
      width: 100%;
      margin-bottom: 12px;
    }

    .search-section input {
      width: 100%;
      padding: 12px 40px 12px 40px;
      border: 2px solid #e4e6eb;
      border-radius: 12px;
      font-size: 15px;
      transition: all 0.2s;
      background: white;
    }

    .search-section input:focus {
      outline: none;
      border-color: #DB5F2A;
      background: white;
      box-shadow: 0 0 0 3px rgba(219, 95, 42, 0.1);
    }

    .search-icon {
      position: absolute;
      left: 14px;
      top: 50%;
      transform: translateY(-50%);
      pointer-events: none;
      color: #65676b;
    }

    .search-icon svg {
      width: 20px;
      height: 20px;
      display: block;
    }

    .clear-search-btn {
      display: none;
      position: absolute;
      right: 12px;
      top: 50%;
      transform: translateY(-50%);
      background: #e4e6eb;
      border: none;
      width: 28px;
      height: 28px;
      border-radius: 50%;
      cursor: pointer;
      font-size: 16px;
      color: #65676b;
      transition: background 0.2s;
    }

    .clear-search-btn:hover {
      background: #d8dadf;
    }

    .content {
      padding: 75px 15px 90px 15px;
      max-width: 1200px;
      margin: 0 auto;
    }

    @media (max-width: 768px) {
      .content {
        padding: 75px 15px 90px 15px;
      }

      .search-section {
        width: 200px;
      }
    }

    .view {
      display: none;
      animation: fadeIn 0.3s ease-in;
    }

    .view.active {
      display: block;
    }

    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(10px); }
      to { opacity: 1; transform: translateY(0); }
    }

    .skeleton {
      background: linear-gradient(90deg, #e4e6eb 25%, #f0f2f5 50%, #e4e6eb 75%);
      background-size: 200% 100%;
      animation: loading 1.5s infinite;
      border-radius: 8px;
    }

    @keyframes loading {
      0% { background-position: 200% 0; }
      100% { background-position: -200% 0; }
    }

    .skeleton-card {
      background: white;
      border-radius: 8px;
      padding: 16px;
      margin-bottom: 12px;
      box-shadow: 0 1px 2px rgba(0,0,0,0.1);
    }

    .skeleton-banner {
      width: 100%;
      height: 200px;
      margin-bottom: 12px;
    }

    .skeleton-line {
      height: 16px;
      margin-bottom: 8px;
    }

    .skeleton-line.short {
      width: 60%;
    }

    .hero-slider {
      position: relative;
      width: 100%;
      height: 280px;
      margin: 0 0 16px 0;
      overflow: hidden;
      background: #000;
      border-radius: 16px;
    }

    .slider-track {
      display: flex;
      transition: transform 0.6s cubic-bezier(0.4, 0, 0.2, 1);
      height: 100%;
    }

    .slide {
      min-width: 100%;
      height: 100%;
      position: relative;
      background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 40px 60px;
    }

    .slide-content {
      text-align: center;
      color: white;
      max-width: 600px;
      z-index: 2;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      transform: translateY(-20px);
    }

    .slide-emoji {
      font-size: 80px;
      margin-bottom: 16px;
      animation: floatEmoji 3s ease-in-out infinite;
    }

    @keyframes floatEmoji {
      0%, 100% { transform: translateY(0px); }
      50% { transform: translateY(-10px); }
    }

    .slide-title {
      font-size: 32px;
      font-weight: 800;
      margin: 0 0 12px 0;
      text-shadow: 0 2px 10px rgba(0,0,0,0.3);
    }

    .slide-description {
      font-size: 18px;
      margin: 0 0 20px 0;
      opacity: 0.95;
    }

    .slide-cta {
      display: inline-block;
      background: white;
      color: #DB5F2A;
      padding: 12px 32px;
      border-radius: 25px;
      font-weight: 700;
      font-size: 16px;
      text-decoration: none;
      box-shadow: 0 4px 15px rgba(0,0,0,0.2);
      transition: all 0.3s;
      cursor: pointer;
      border: none;
      margin: 0 auto;
    }

    .slide-cta:hover {
      transform: translateY(-2px);
      box-shadow: 0 6px 20px rgba(0,0,0,0.3);
    }

    .slider-dots {
      display: flex;
      gap: 8px;
      justify-content: center;
      padding: 16px 0;
    }

    .slider-dot {
      width: 10px;
      height: 10px;
      border-radius: 50%;
      background: #d8dadf;
      cursor: pointer;
      transition: all 0.3s;
      border: none;
      padding: 0;
    }

    .slider-dot.active {
      background: #DB5F2A;
      width: 28px;
      border-radius: 5px;
    }

    .filters-container {
      background: white;
      padding: 16px;
      margin: 0 0 12px 0;
      border-radius: 16px;
      border: 1px solid #e4e6eb;
      overflow-x: auto;
      -webkit-overflow-scrolling: touch;
      scrollbar-width: none;
    }

    .filters-container::-webkit-scrollbar {
      display: none;
    }

    .filters-scroll {
      display: flex;
      gap: 12px;
      padding: 4px 0;
    }

    .filter-chip {
      display: flex;
      align-items: center;
      gap: 8px;
      padding: 10px 20px;
      border-radius: 24px;
      background: #f0f2f5;
      border: 2px solid transparent;
      cursor: pointer;
      transition: all 0.3s;
      white-space: nowrap;
      font-size: 15px;
      font-weight: 600;
      color: #65676b;
    }

    .filter-chip:hover {
      background: #e4e6eb;
      transform: translateY(-2px);
    }

    .filter-chip.active {
      background: linear-gradient(135deg, #DB5F2A 0%, #b34a1f 100%);
      color: white;
      border-color: #DB5F2A;
      box-shadow: 0 4px 12px rgba(219, 95, 42, 0.3);
    }

    .filter-chip-icon {
      font-size: 18px;
    }

    .categories-container {
      background: white;
      padding: 16px;
      margin: 0 0 16px 0;
      border-radius: 16px;
      border: 1px solid #e4e6eb;
      overflow-x: auto;
      -webkit-overflow-scrolling: touch;
      scrollbar-width: none;
    }

    .categories-container::-webkit-scrollbar {
      display: none;
    }

    .categories-scroll {
      display: flex;
      gap: 16px;
      padding: 4px 0;
    }

    .category-item {
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 8px;
      min-width: 70px;
      cursor: pointer;
      transition: transform 0.2s;
    }

    .category-item:hover {
      transform: scale(1.05);
    }

    .category-icon {
      width: 64px;
      height: 64px;
      border-radius: 50%;
      background: linear-gradient(135deg, #f0f2f5 0%, #e4e6eb 100%);
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 28px;
      box-shadow: 0 2px 8px rgba(0,0,0,0.08);
      transition: all 0.3s;
      border: 3px solid transparent;
    }

    .category-item.active .category-icon {
      background: linear-gradient(135deg, #DB5F2A 0%, #b34a1f 100%);
      border-color: #DB5F2A;
      box-shadow: 0 4px 12px rgba(219,95,42,0.3);
      transform: scale(1.1);
    }

    .category-item.active .category-label {
      color: #DB5F2A;
      font-weight: 700;
    }

    .category-label {
      font-size: 13px;
      color: #65676b;
      font-weight: 600;
      text-align: center;
      transition: color 0.3s;
    }

    .restaurant-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 12px;
      margin-bottom: 20px;
    }

    @media (max-width: 1024px) {
      .restaurant-grid {
        grid-template-columns: repeat(2, 1fr);
      }
    }

    .restaurant-card {
      background: white;
      border-radius: 8px;
      overflow: hidden;
      box-shadow: 0 1px 2px rgba(0,0,0,0.1);
      cursor: pointer;
      transition: box-shadow 0.2s;
    }

    .restaurant-card:hover {
      box-shadow: 0 2px 8px rgba(0,0,0,0.15);
    }

    .restaurant-banner {
      height: 100px;
      background: linear-gradient(135deg, #DB5F2A 0%, #b34a1f 100%);
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 40px;
      position: relative;
      overflow: visible;
    }

    .restaurant-profile-pic {
      position: absolute;
      bottom: -30px;
      left: 16px;
      width: 80px;
      height: 80px;
      border-radius: 50%;
      background: white;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 48px;
      border: 4px solid white;
      box-shadow: 0 2px 12px rgba(0,0,0,0.15);
      z-index: 10;
    }

    .category-badge {
      position: absolute;
      top: 12px;
      right: 12px;
      background: rgba(255, 255, 255, 0.95);
      color: #DB5F2A;
      padding: 8px 16px;
      border-radius: 20px;
      font-size: 14px;
      font-weight: 700;
      box-shadow: 0 2px 8px rgba(0, 0, 0, 0.15);
      backdrop-filter: blur(10px);
      z-index: 10;
    }

    .restaurant-info {
      padding: 16px;
      padding-top: 40px;
    }

    .restaurant-name {
      font-size: 20px;
      font-weight: 700;
      margin: 0 0 8px 0;
      color: #050505;
    }

    .restaurant-description {
      font-size: 15px;
      color: #65676b;
      margin: 0 0 12px 0;
      line-height: 1.3333;
    }

    .restaurant-meta {
      display: flex;
      gap: 12px;
      align-items: center;
      font-size: 13px;
      color: #65676b;
    }

    .restaurant-rating {
      display: flex;
      align-items: center;
      gap: 4px;
      font-weight: 600;
      color: #DB5F2A;
    }

    .restaurant-profile {
      background: white;
      border-radius: 8px;
      overflow: hidden;
      box-shadow: 0 1px 2px rgba(0,0,0,0.1);
      margin-bottom: 16px;
    }

    .profile-banner {
      height: 250px;
      background: linear-gradient(135deg, #DB5F2A 0%, #b34a1f 100%);
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 120px;
      position: relative;
    }

    .profile-top-actions {
      position: absolute;
      top: 16px;
      right: 16px;
      display: flex;
      gap: 8px;
      z-index: 20;
    }

    .profile-avatar-container {
      position: relative;
      padding: 0 20px;
      margin-top: -80px;
      margin-bottom: 16px;
      display: flex;
      justify-content: space-between;
      align-items: flex-end;
    }

    .profile-avatar {
      width: 160px;
      height: 160px;
      border-radius: 50%;
      background: white;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 80px;
      border: 5px solid white;
      box-shadow: 0 2px 12px rgba(0,0,0,0.15);
      position: relative;
    }

    .profile-info {
      padding: 0 20px 20px 20px;
    }

    .profile-header {
      margin-bottom: 12px;
    }

    .social-links {
      display: flex;
      gap: 12px;
      padding-bottom: 8px;
    }

    .social-icon {
      width: 44px;
      height: 44px;
      border-radius: 50%;
      display: flex;
      align-items: center;
      justify-content: center;
      color: white;
      text-decoration: none;
      transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
      font-size: 20px;
      box-shadow: 0 2px 8px rgba(0,0,0,0.15);
      position: relative;
      overflow: hidden;
    }

    .social-icon::before {
      content: '';
      position: absolute;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      background: rgba(255,255,255,0.2);
      transform: scale(0);
      border-radius: 50%;
      transition: transform 0.4s cubic-bezier(0.4, 0, 0.2, 1);
    }

    .social-icon:hover::before {
      transform: scale(1);
    }

    .social-icon:hover {
      transform: translateY(-4px);
      box-shadow: 0 6px 16px rgba(0,0,0,0.25);
    }

    .social-icon.instagram {
      background: linear-gradient(45deg, #f09433 0%, #e6683c 25%, #dc2743 50%, #cc2366 75%, #bc1888 100%);
    }

    .social-icon.facebook {
      background: #1877f2;
    }

    .social-icon.twitter {
      background: #1da1f2;
    }

    .social-icon.tiktok {
      background: linear-gradient(45deg, #00f2ea 0%, #ff0050 100%);
    }

    .social-label {
      font-size: 13px;
      color: #65676b;
      font-weight: 600;
      margin-bottom: 12px;
    }

    .profile-title h2 {
      margin: 0 0 8px 0;
      font-size: 32px;
      color: #050505;
      font-weight: 700;
    }

    .profile-meta {
      font-size: 15px;
      color: #65676b;
      display: flex;
      gap: 16px;
      flex-wrap: wrap;
    }

    .back-btn {
      background: rgba(255, 255, 255, 0.95);
      color: #050505;
      border: none;
      padding: 10px 16px;
      border-radius: 8px;
      font-size: 15px;
      font-weight: 600;
      cursor: pointer;
      transition: all 0.2s;
      box-shadow: 0 2px 8px rgba(0, 0, 0, 0.15);
      backdrop-filter: blur(10px);
    }

    .back-btn:hover {
      background: white;
      transform: translateY(-2px);
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.2);
    }

    .share-btn {
      background: rgba(219, 95, 42, 0.95);
      color: white;
      border: none;
      padding: 10px 16px;
      border-radius: 8px;
      font-size: 15px;
      font-weight: 600;
      cursor: pointer;
      transition: all 0.2s;
      display: flex;
      align-items: center;
      gap: 6px;
      box-shadow: 0 2px 8px rgba(0, 0, 0, 0.15);
      backdrop-filter: blur(10px);
    }

    .share-btn:hover {
      background: #DB5F2A;
      transform: translateY(-2px);
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.2);
    }

    .profile-actions {
      display: flex;
      gap: 8px;
    }

    .menu-section {
      margin-top: 16px;
    }

    .menu-section h3 {
      font-size: 24px;
      color: #050505;
      margin: 0 0 16px 0;
      font-weight: 700;
    }

    .menu-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 12px;
    }

    @media (max-width: 1024px) {
      .menu-grid {
        grid-template-columns: repeat(2, 1fr);
      }
    }

    .menu-item {
      background: white;
      padding: 16px;
      border-radius: 8px;
      box-shadow: 0 1px 2px rgba(0,0,0,0.1);
      transition: box-shadow 0.2s;
      display: flex;
      flex-direction: column;
    }

    .menu-item:hover {
      box-shadow: 0 2px 8px rgba(0,0,0,0.15);
    }

    .item-image {
      width: 100%;
      height: 150px;
      background: linear-gradient(135deg, #f0f2f5 0%, #e4e6eb 100%);
      border-radius: 8px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 64px;
      margin-bottom: 12px;
    }

    @media (max-width: 1024px) {
      .menu-item {
        display: flex;
        flex-direction: column;
      }

      .item-image {
        height: 120px;
        margin-bottom: 12px;
      }

      .menu-item-content {
        display: flex;
        flex-direction: column;
        height: 100%;
      }

      .item-header {
        flex-direction: column;
        align-items: start;
        gap: 4px;
      }

      .item-price {
        font-size: 17px;
      }
    }

    .item-header {
      display: flex;
      justify-content: space-between;
      align-items: start;
      margin-bottom: 8px;
    }

    .item-name {
      font-size: 17px;
      font-weight: 600;
      color: #050505;
      margin: 0;
    }

    .item-price {
      font-size: 17px;
      font-weight: 700;
      color: #DB5F2A;
      white-space: nowrap;
    }

    .item-description {
      font-size: 15px;
      color: #65676b;
      margin: 0 0 12px 0;
      line-height: 1.3333;
    }

    .add-to-cart {
      width: 100%;
      background: #DB5F2A;
      color: white;
      border: none;
      padding: 10px;
      border-radius: 6px;
      font-size: 15px;
      font-weight: 600;
      cursor: pointer;
      transition: background 0.2s;
    }

    .add-to-cart:hover {
      background: #b34a1f;
    }

    .add-to-cart:disabled {
      background: #e4e6eb;
      color: #bcc0c4;
      cursor: not-allowed;
    }

    .cart-container {
      background: white;
      border-radius: 8px;
      padding: 20px;
      box-shadow: 0 1px 2px rgba(0,0,0,0.1);
    }

    .cart-empty {
      text-align: center;
      padding: 60px 20px;
      color: #65676b;
    }

    .cart-empty-icon {
      font-size: 80px;
      margin-bottom: 16px;
      opacity: 0.5;
    }

    .delivery-options {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 12px;
      margin-bottom: 20px;
    }

    .delivery-option {
      padding: 16px;
      border: 2px solid #e4e6eb;
      border-radius: 8px;
      cursor: pointer;
      transition: all 0.2s;
      text-align: center;
      background: white;
    }

    .delivery-option:hover {
      border-color: #DB5F2A;
      background: #fef5f4;
    }

    .delivery-option.selected {
      border-color: #DB5F2A;
      background: #ffe8e5;
    }

    .delivery-option-icon {
      font-size: 32px;
      margin-bottom: 8px;
    }

    .delivery-option-title {
      font-size: 17px;
      font-weight: 700;
      color: #050505;
      margin-bottom: 4px;
    }

    .delivery-option-price {
      font-size: 15px;
      color: #DB5F2A;
      font-weight: 600;
    }

    .cart-items {
      margin-bottom: 20px;
    }

    .cart-item {
      display: flex;
      gap: 12px;
      align-items: center;
      padding: 16px;
      background: #f0f2f5;
      border-radius: 8px;
      margin-bottom: 8px;
    }

    .cart-item-image {
      width: 80px;
      height: 80px;
      min-width: 80px;
      background: linear-gradient(135deg, #f0f2f5 0%, #e4e6eb 100%);
      border-radius: 8px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 48px;
      box-shadow: 0 2px 8px rgba(0,0,0,0.08);
    }

    .cart-item-info {
      flex: 1;
      min-width: 0;
    }

    .cart-item-name {
      font-size: 17px;
      font-weight: 600;
      color: #050505;
      margin: 0 0 4px 0;
    }

    .cart-item-restaurant {
      font-size: 13px;
      color: #65676b;
      margin: 0;
    }

    .cart-item-details {
      font-size: 12px;
      color: #8a8d91;
      margin: 4px 0 0 0;
      font-style: italic;
    }

    .cart-item-actions {
      display: flex;
      align-items: center;
      gap: 12px;
    }

    .quantity-controls {
      display: flex;
      align-items: center;
      gap: 8px;
      background: white;
      border-radius: 6px;
      padding: 4px;
    }

    .qty-btn {
      background: #DB5F2A;
      color: white;
      border: none;
      width: 32px;
      height: 32px;
      border-radius: 4px;
      font-size: 18px;
      cursor: pointer;
      transition: background 0.2s;
      display: flex;
      align-items: center;
      justify-content: center;
      font-weight: 600;
    }

    .qty-btn:hover {
      background: #b34a1f;
    }

    .qty-display {
      font-size: 17px;
      font-weight: 600;
      color: #050505;
      min-width: 28px;
      text-align: center;
    }

    .cart-item-price {
      font-size: 17px;
      font-weight: 700;
      color: #DB5F2A;
      margin-left: 12px;
    }

    .remove-btn {
      background: #e4e6eb;
      color: #65676b;
      border: none;
      width: 32px;
      height: 32px;
      border-radius: 50%;
      font-size: 18px;
      cursor: pointer;
      transition: background 0.2s;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .remove-btn:hover {
      background: #fa383e;
      color: white;
    }

    .cart-total {
      border-top: 1px solid #e4e6eb;
      padding-top: 16px;
      margin-bottom: 20px;
    }

    .total-row {
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-size: 24px;
      font-weight: 700;
      color: #050505;
    }

    .customer-form {
      margin-bottom: 20px;
    }

    .form-group {
      margin-bottom: 16px;
    }

    .form-label {
      display: block;
      font-size: 15px;
      font-weight: 600;
      color: #050505;
      margin-bottom: 8px;
    }

    .form-input {
      width: 100%;
      padding: 12px;
      border: 1px solid #ccd0d5;
      border-radius: 6px;
      font-size: 15px;
      transition: border-color 0.2s;
      background: #f0f2f5;
    }

    .form-input:focus {
      outline: none;
      border-color: #DB5F2A;
      background: white;
    }

    .form-input.textarea {
      min-height: 80px;
      resize: vertical;
      font-family: inherit;
    }

    .whatsapp-btn {
      width: 100%;
      background: #25d366;
      color: white;
      border: none;
      padding: 14px;
      border-radius: 6px;
      font-size: 17px;
      font-weight: 600;
      cursor: pointer;
      transition: background 0.2s;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 10px;
    }

    .whatsapp-btn:hover {
      background: #20ba5a;
    }

    .whatsapp-btn:disabled {
      background: #e4e6eb;
      color: #bcc0c4;
      cursor: not-allowed;
    }

    .orders-list {
      display: flex;
      flex-direction: column;
      gap: 12px;
    }

    .order-card {
      background: white;
      border-radius: 8px;
      padding: 16px;
      box-shadow: 0 1px 2px rgba(0,0,0,0.1);
    }

    .order-header {
      display: flex;
      justify-content: space-between;
      align-items: start;
      margin-bottom: 12px;
      padding-bottom: 12px;
      border-bottom: 1px solid #e4e6eb;
    }

    .order-restaurant {
      font-size: 20px;
      font-weight: 700;
      color: #050505;
      margin: 0 0 4px 0;
    }

    .order-date {
      font-size: 13px;
      color: #65676b;
    }

    .order-status {
      padding: 6px 12px;
      border-radius: 16px;
      font-size: 13px;
      font-weight: 600;
      background: #ffe8e5;
      color: #DB5F2A;
    }

    .order-items {
      font-size: 15px;
      color: #65676b;
      margin-bottom: 12px;
      line-height: 1.3333;
    }

    .order-footer {
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .order-total {
      font-size: 20px;
      font-weight: 700;
      color: #DB5F2A;
    }

    .cart-count-badge {
      position: absolute;
      top: -8px;
      right: -8px;
      background: linear-gradient(135deg, #ff4757 0%, #ff6348 100%);
      color: white;
      min-width: 22px;
      height: 22px;
      border-radius: 11px;
      display: none;
      align-items: center;
      justify-content: center;
      font-size: 12px;
      font-weight: 800;
      border: 3px solid white;
      padding: 0 6px;
      box-shadow: 0 4px 12px rgba(255, 71, 87, 0.5), 0 2px 4px rgba(0, 0, 0, 0.2);
      z-index: 10;
      transition: all 0.4s cubic-bezier(0.68, -0.55, 0.265, 1.55);
      letter-spacing: -0.5px;
    }

    .cart-count-badge.visible {
      display: flex !important;
      animation: pulse 2s ease-in-out infinite;
    }

    @keyframes pulse {
      0%, 100% { 
        box-shadow: 0 4px 12px rgba(255, 71, 87, 0.5), 0 2px 4px rgba(0, 0, 0, 0.2);
      }
      50% { 
        box-shadow: 0 4px 20px rgba(255, 71, 87, 0.8), 0 2px 6px rgba(0, 0, 0, 0.3);
        transform: scale(1.05);
      }
    }

    /* Modal de personalización */
    .modal-overlay {
      position: fixed;
      top: 0;
      left: 0;
      right: 0;
      bottom: 0;
      background: rgba(0, 0, 0, 0.75);
      display: flex;
      align-items: center;
      justify-content: center;
      z-index: 2000;
      padding: 20px;
      animation: fadeIn 0.2s ease-in;
      backdrop-filter: blur(4px);
    }

    .modal-content {
      background: white;
      border-radius: 20px;
      max-width: 540px;
      width: 100%;
      max-height: 90%;
      overflow-y: auto;
      box-shadow: 0 20px 60px rgba(0, 0, 0, 0.4);
      animation: slideUp 0.3s cubic-bezier(0.34, 1.56, 0.64, 1);
    }

    @keyframes slideUp {
      from {
        opacity: 0;
        transform: translateY(50px) scale(0.95);
      }
      to {
        opacity: 1;
        transform: translateY(0) scale(1);
      }
    }

    .modal-header {
      padding: 28px 28px 20px 28px;
      border-bottom: 2px solid #e4e6eb;
      display: flex;
      flex-direction: column;
      align-items: center;
      text-align: center;
      position: relative;
    }

    .modal-title {
      font-size: 28px;
      font-weight: 800;
      color: #050505;
      margin: 0;
      line-height: 1.2;
    }

    .modal-close {
      position: absolute;
      top: 20px;
      right: 20px;
      background: #f0f2f5;
      border: none;
      width: 40px;
      height: 40px;
      border-radius: 50%;
      font-size: 24px;
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: center;
      transition: all 0.2s;
      color: #65676b;
    }

    .modal-close:hover {
      background: #e4e6eb;
      transform: scale(1.1);
    }

    .modal-body {
      padding: 20px;
    }

    .modal-section {
      margin-bottom: 28px;
    }

    .modal-section:last-child {
      margin-bottom: 0;
    }

    .modal-section-title {
      font-size: 20px;
      font-weight: 800;
      color: #050505;
      margin: 0 0 16px 0;
      text-align: center;
    }

    .size-options {
      display: flex;
      flex-direction: column;
      gap: 8px;
    }

    .size-option {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 16px 20px;
      border: 3px solid #e4e6eb;
      border-radius: 12px;
      cursor: pointer;
      transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
      background: white;
    }

    .size-option:hover {
      border-color: #DB5F2A;
      background: #fef5f4;
      transform: translateX(4px);
      box-shadow: 0 4px 12px rgba(219, 95, 42, 0.15);
    }

    .size-option.selected {
      border-color: #DB5F2A;
      background: #ffe8e5;
      box-shadow: 0 4px 16px rgba(219, 95, 42, 0.25);
    }

    .size-option-name {
      font-size: 18px;
      font-weight: 700;
      color: #050505;
    }

    .size-option-price {
      font-size: 18px;
      font-weight: 800;
      color: #DB5F2A;
    }

    .extras-list {
      display: flex;
      flex-direction: column;
      gap: 8px;
    }

    .extra-option {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 16px 20px;
      border: 3px solid #e4e6eb;
      border-radius: 12px;
      cursor: pointer;
      transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
      background: white;
    }

    .extra-option:hover {
      border-color: #DB5F2A;
      background: #fef5f4;
      transform: translateX(4px);
      box-shadow: 0 4px 12px rgba(219, 95, 42, 0.15);
    }

    .extra-option.selected {
      border-color: #DB5F2A;
      background: #ffe8e5;
      box-shadow: 0 4px 16px rgba(219, 95, 42, 0.25);
    }

    .extra-option-left {
      display: flex;
      align-items: center;
      gap: 14px;
    }

    .extra-checkbox {
      width: 28px;
      height: 28px;
      border: 3px solid #DB5F2A;
      border-radius: 6px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 18px;
      font-weight: 900;
      transition: all 0.2s;
    }

    .extra-option-name {
      font-size: 18px;
      font-weight: 700;
      color: #050505;
    }

    .extra-option-price {
      font-size: 18px;
      font-weight: 800;
      color: #DB5F2A;
    }

    .modal-footer {
      padding: 24px 28px;
      border-top: 2px solid #e4e6eb;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 20px;
      background: #f9fafb;
    }

    .modal-total {
      font-size: 32px;
      font-weight: 900;
      color: #050505;
      display: flex;
      flex-direction: column;
      gap: 4px;
    }

    .modal-total::before {
      content: 'Total';
      font-size: 14px;
      font-weight: 600;
      color: #65676b;
      text-transform: uppercase;
      letter-spacing: 0.5px;
    }

    .modal-add-btn {
      background: linear-gradient(135deg, #DB5F2A 0%, #b34a1f 100%);
      color: white;
      border: none;
      padding: 16px 32px;
      border-radius: 12px;
      font-size: 18px;
      font-weight: 800;
      cursor: pointer;
      transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
      box-shadow: 0 4px 12px rgba(219, 95, 42, 0.3);
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .modal-add-btn:hover {
      background: linear-gradient(135deg, #b34a1f 0%, #8f3819 100%);
      transform: translateY(-2px);
      box-shadow: 0 6px 20px rgba(219, 95, 42, 0.4);
    }

    .modal-add-btn:active {
      transform: translateY(0);
    }

    @media (max-width: 768px) {
      .cart-item {
        flex-wrap: wrap;
      }

      .cart-item-image {
        width: 70px;
        height: 70px;
        min-width: 70px;
        font-size: 40px;
      }

      .cart-item-info {
        flex: 1;
        min-width: 200px;
      }

      .cart-item-actions {
        width: 100%;
        justify-content: space-between;
        margin-top: 8px;
      }

      .profile-title h2 {
        font-size: 24px;
      }
    }

    @media (max-width: 600px) {
      .restaurant-grid {
        grid-template-columns: repeat(2, 1fr);
      }

      .menu-grid {
        grid-template-columns: repeat(2, 1fr);
      }

      .category-icon {
        width: 56px;
        height: 56px;
        font-size: 24px;
      }

      .category-item {
        min-width: 60px;
      }

      .hero-slider {
        height: 240px;
      }

      .slide {
        padding: 24px 32px;
      }

      .slide-emoji {
        font-size: 60px;
      }

      .slide-title {
        font-size: 24px;
      }

      .slide-description {
        font-size: 15px;
      }
    }
  </style>
  <style>@view-transition { navigation: auto; }</style>
  <script src="/_sdk/data_sdk.js" type="text/javascript"></script>
  <script src="https://cdn.tailwindcss.com" type="text/javascript"></script>
 </head>
 <body>
  <div class="app-container"><!-- Top Header -->
   <header class="top-header">
    <div class="header-content">
     <div class="logo-section">
      <div class="logo-icon">
       🍦
      </div>
      <div class="logo-text">
       <h1>Guiapp</h1>
       <p>Pedidos Express 🚀</p>
      </div>
     </div>
     <div class="location-dropdown"><button class="location-button" id="location-button" onclick="toggleLocationMenu()">
       <div class="location-icon">
        📍
       </div>
       <div class="location-text"><span class="location-label">Ubicación</span> <span class="location-selected" id="location-selected">Osorno</span>
       </div><span class="dropdown-arrow">▼</span> </button>
      <div class="location-menu" id="location-menu">
       <div class="location-menu-item selected" onclick="selectLocation('Osorno')"><span class="location-menu-item-icon">📍</span> <span>Osorno</span>
       </div>
       <div class="location-menu-item" onclick="selectLocation('Rahue Alto Sur')"><span class="location-menu-item-icon">📍</span> <span>Rahue Alto Sur</span>
       </div>
       <div class="location-menu-item" onclick="selectLocation('Rahue Alto Norte')"><span class="location-menu-item-icon">📍</span> <span>Rahue Alto Norte</span>
       </div>
       <div class="location-menu-item" onclick="selectLocation('Ovejería')"><span class="location-menu-item-icon">📍</span> <span>Ovejería</span>
       </div>
       <div class="location-menu-item" onclick="selectLocation('Francke')"><span class="location-menu-item-icon">📍</span> <span>Francke</span>
       </div>
       <div class="location-menu-item" onclick="selectLocation('Oriente')"><span class="location-menu-item-icon">📍</span> <span>Oriente</span>
       </div>
      </div>
     </div>
    </div>
   </header><!-- Bottom Navigation -->
   <nav class="bottom-nav">
    <div class="bottom-nav-inner"><button class="nav-tab active" data-view="restaurants">
      <div class="nav-tab-icon">
       <svg width="28" height="28" viewbox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M3 9l9-7 9 7v11a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2z"></path> <polyline points="9 22 9 12 15 12 15 22"></polyline>
       </svg>
      </div><span class="nav-tab-label">Inicio</span> </button> <button class="nav-tab" data-view="cart">
      <div class="nav-tab-icon" style="position: relative;">
       <svg width="32" height="32" viewbox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><circle cx="9" cy="21" r="1"></circle> <circle cx="20" cy="21" r="1"></circle> <path d="M1 1h4l2.68 13.39a2 2 0 0 0 2 1.61h9.72a2 2 0 0 0 2-1.61L23 6H6"></path>
       </svg><span class="cart-count-badge" id="cart-count-badge">0</span>
      </div><span class="nav-tab-label">Carrito</span> </button> <button class="nav-tab" data-view="orders">
      <div class="nav-tab-icon">
       <svg width="28" height="28" viewbox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"></path> <polyline points="14 2 14 8 20 8"></polyline> <line x1="16" y1="13" x2="8" y2="13"></line> <line x1="16" y1="17" x2="8" y2="17"></line> <polyline points="10 9 9 9 8 9"></polyline>
       </svg>
      </div><span class="nav-tab-label">Pedidos</span> </button>
    </div>
   </nav>
   <div class="content"><!-- Vista de Restaurantes -->
    <div class="view active" id="restaurants-view"><!-- Hero Slider -->
     <div class="hero-slider">
      <div class="slider-track" id="slider-track"></div>
     </div>
     <div class="slider-dots" id="slider-dots"></div><!-- Buscador -->
     <div class="search-section"><input type="text" id="search-input" placeholder="Buscar restaurantes o comida..." onkeyup="handleSearch()"> <span class="search-icon">
       <svg viewbox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="11" cy="11" r="8"></circle> <path d="m21 21-4.35-4.35"></path>
       </svg></span> <button id="clear-search" class="clear-search-btn" onclick="clearSearch()">✕</button>
     </div><!-- Filtros -->
     <div class="filters-container">
      <div class="filters-scroll">
       <div class="filter-chip" id="filter-free-delivery" onclick="toggleFilter('freeDelivery')"><span class="filter-chip-icon">🚚</span> <span>Envío Gratis</span>
       </div>
       <div class="filter-chip" id="filter-promo" onclick="toggleFilter('hasPromo')"><span class="filter-chip-icon">🏷️</span> <span>Promociones</span>
       </div>
       <div class="filter-chip" id="filter-price-1" onclick="toggleFilter('price-$')"><span class="filter-chip-icon">💵</span> <span>Económico ($)</span>
       </div>
       <div class="filter-chip" id="filter-price-2" onclick="toggleFilter('price-$$')"><span class="filter-chip-icon">💰</span> <span>Moderado ($$)</span>
       </div>
       <div class="filter-chip" id="filter-price-3" onclick="toggleFilter('price-$$$')"><span class="filter-chip-icon">💎</span> <span>Premium ($$$)</span>
       </div>
      </div>
     </div><!-- Categories -->
     <div class="categories-container">
      <div class="categories-scroll" id="categories-scroll">
       <div class="category-item active" onclick="filterByCategory('all')">
        <div class="category-icon">
         🍽️
        </div><span class="category-label">Todas</span>
       </div>
       <div class="category-item" onclick="filterByCategory('Pizza')">
        <div class="category-icon">
         🍕
        </div><span class="category-label">Pizza</span>
       </div>
       <div class="category-item" onclick="filterByCategory('Japonesa')">
        <div class="category-icon">
         🍣
        </div><span class="category-label">Japonesa</span>
       </div>
       <div class="category-item" onclick="filterByCategory('Hamburguesas')">
        <div class="category-icon">
         🍔
        </div><span class="category-label">Burgers</span>
       </div>
       <div class="category-item" onclick="filterByCategory('Mexicana')">
        <div class="category-icon">
         🌮
        </div><span class="category-label">Mexicana</span>
       </div>
       <div class="category-item" onclick="filterByCategory('Helados')">
        <div class="category-icon">
         🍦
        </div><span class="category-label">Helados</span>
       </div>
      </div>
     </div>
     <div class="restaurant-grid" id="restaurant-grid"><!-- Skeleton loading cards -->
      <div class="skeleton-card">
       <div class="skeleton skeleton-banner"></div>
       <div class="skeleton skeleton-line"></div>
       <div class="skeleton skeleton-line short"></div>
      </div>
      <div class="skeleton-card">
       <div class="skeleton skeleton-banner"></div>
       <div class="skeleton skeleton-line"></div>
       <div class="skeleton skeleton-line short"></div>
      </div>
      <div class="skeleton-card">
       <div class="skeleton skeleton-banner"></div>
       <div class="skeleton skeleton-line"></div>
       <div class="skeleton skeleton-line short"></div>
      </div>
      <div class="skeleton-card">
       <div class="skeleton skeleton-banner"></div>
       <div class="skeleton skeleton-line"></div>
       <div class="skeleton skeleton-line short"></div>
      </div>
     </div>
    </div><!-- Vista de Perfil de Restaurante -->
    <div class="view" id="profile-view">
     <div class="restaurant-profile">
      <div class="profile-banner" id="profile-banner"></div>
      <div class="profile-avatar-container">
       <div class="profile-avatar" id="profile-avatar"></div>
      </div>
      <div class="profile-info">
       <div class="profile-header">
        <div class="profile-title">
         <h2 id="profile-name"></h2>
         <div class="profile-meta"><span id="profile-rating"></span> <span id="profile-category"></span> <span id="profile-delivery"></span>
         </div>
        </div>
       </div>
       <p id="profile-description"></p>
      </div>
     </div>
     <div class="menu-section" id="menu-section"></div>
    </div><!-- Vista de Carrito -->
    <div class="view" id="cart-view">
     <div class="cart-container">
      <div style="display: flex; justify-content: space-between; align-items: center; margin-bottom: 20px;"><button class="back-btn" onclick="showView('restaurants')" style="margin: 0;">�� Atrás</button>
       <h2 style="margin: 0; color: #2d3748;">Tu Carrito</h2><button class="back-btn" onclick="clearCart()" style="margin: 0; background: #fa383e; color: white;" onmouseover="this.style.background='#dc3545'" onmouseout="this.style.background='#fa383e'">🗑️ Vaciar</button>
      </div>
      <div id="cart-content"></div>
     </div>
    </div><!-- Vista de Pedidos -->
    <div class="view" id="orders-view">
     <div class="orders-list" id="orders-list"></div>
    </div>
   </div>
  </div>
  <script>
    // Variable global para controlar la inicialización
    let sdkInitialized = false;

    // Configuración
    const defaultConfig = {
      app_title: "Pedidos Express",
      welcome_message: "Elige tu restaurante favorito"
    };

    // Datos de restaurantes de ejemplo
    const restaurants = [
      {
        id: "rest1",
        name: "Pizza Napolitana",
        emoji: "🍕",
        description: "Las mejores pizzas artesanales de la ciudad",
        rating: "4.8 ⭐",
        category: "Pizza",
        delivery: "30-40 min",
        phone: "1234567890",
        freeDelivery: false,
        hasPromo: true,
        priceRange: "$$",
        url: "pizza-napolitana",
        address: "Av. Providencia 1234, Providencia",
        socials: {
          instagram: "pizzanapolitana",
          facebook: "pizzanapolitana",
          twitter: "pizzanapo"
        },
        schedule: {
          monday: { open: "11:00", close: "23:00" },
          tuesday: { open: "11:00", close: "23:00" },
          wednesday: { open: "11:00", close: "23:00" },
          thursday: { open: "11:00", close: "23:00" },
          friday: { open: "11:00", close: "00:00" },
          saturday: { open: "11:00", close: "00:00" },
          sunday: { open: "12:00", close: "22:00" }
        },
        menuCategories: [
          {
            id: "pizzas-clasicas",
            name: "Pizzas Clásicas",
            emoji: "🍕",
            items: [
              { 
                id: "p1", 
                name: "Margherita", 
                description: "Tomate, mozzarella y albahaca fresca", 
                price: 8990, 
                image: "🍕",
                sizes: [
                  { name: "Pequeña", priceModifier: 0 },
                  { name: "Mediana", priceModifier: 2000 },
                  { name: "Grande", priceModifier: 4000 },
                  { name: "Familiar", priceModifier: 6500 }
                ],
                extras: [
                  { name: "Queso extra", price: 1500 },
                  { name: "Aceitunas", price: 1000 },
                  { name: "Albahaca fresca", price: 800 },
                  { name: "Orégano", price: 500 }
                ]
              },
              { 
                id: "p2", 
                name: "Pepperoni", 
                description: "Pepperoni, mozzarella y salsa especial", 
                price: 10990, 
                image: "🍕",
                sizes: [
                  { name: "Pequeña", priceModifier: 0 },
                  { name: "Mediana", priceModifier: 2000 },
                  { name: "Grande", priceModifier: 4000 },
                  { name: "Familiar", priceModifier: 6500 }
                ],
                extras: [
                  { name: "Pepperoni extra", price: 2000 },
                  { name: "Queso extra", price: 1500 },
                  { name: "Jalapeños", price: 1000 },
                  { name: "Orégano", price: 500 }
                ]
              }
            ]
          },
          {
            id: "pizzas-especiales",
            name: "Pizzas Especiales",
            emoji: "⭐",
            items: [
              { 
                id: "p3", 
                name: "Vegetariana", 
                description: "Pimientos, champiñones, cebolla y aceitunas", 
                price: 9990, 
                image: "������",
                sizes: [
                  { name: "Pequeña", priceModifier: 0 },
                  { name: "Mediana", priceModifier: 2000 },
                  { name: "Grande", priceModifier: 4000 },
                  { name: "Familiar", priceModifier: 6500 }
                ],
                extras: [
                  { name: "Champiñones extra", price: 1500 },
                  { name: "Pimientos extra", price: 1000 },
                  { name: "Aceitunas extra", price: 1000 },
                  { name: "Cebolla caramelizada", price: 1500 }
                ]
              },
              { 
                id: "p4", 
                name: "Cuatro Quesos", 
                description: "Mozzarella, gorgonzola, parmesano y provolone", 
                price: 11990, 
                image: "🍕",
                sizes: [
                  { name: "Pequeña", priceModifier: 0 },
                  { name: "Mediana", priceModifier: 2000 },
                  { name: "Grande", priceModifier: 4000 },
                  { name: "Familiar", priceModifier: 6500 }
                ],
                extras: [
                  { name: "Queso extra", price: 1500 },
                  { name: "Gorgonzola extra", price: 2000 },
                  { name: "Miel", price: 1000 },
                  { name: "Nueces", price: 1500 }
                ]
              }
            ]
          }
        ]
      },
      {
        id: "rest2",
        name: "Sushi Express",
        emoji: "🍣",
        description: "Sushi fresco y auténtica cocina japonesa",
        rating: "4.9 ⭐",
        category: "Japonesa",
        delivery: "25-35 min",
        phone: "1234567891",
        freeDelivery: true,
        hasPromo: false,
        priceRange: "$$$",
        url: "sushi-express",
        address: "Av. Las Condes 9820, Las Condes",
        socials: {
          instagram: "sushiexpress",
          facebook: "sushiexpressofficial",
          tiktok: "sushiexpress"
        },
        schedule: {
          monday: null,
          tuesday: { open: "12:00", close: "22:30" },
          wednesday: { open: "12:00", close: "22:30" },
          thursday: { open: "12:00", close: "22:30" },
          friday: { open: "12:00", close: "23:30" },
          saturday: { open: "12:00", close: "23:30" },
          sunday: { open: "12:00", close: "22:00" }
        },
        menuCategories: [
          {
            id: "rolls",
            name: "Rolls",
            emoji: "🍣",
            items: [
              { 
                id: "s1", 
                name: "Roll California", 
                description: "Cangrejo, aguacate y pepino", 
                price: 6990, 
                image: "🍣",
                sizes: [
                  { name: "6 piezas", priceModifier: 0 },
                  { name: "12 piezas", priceModifier: 5000 },
                  { name: "18 piezas", priceModifier: 9500 }
                ],
                extras: [
                  { name: "Salsa de soya extra", price: 500 },
                  { name: "Wasabi extra", price: 500 },
                  { name: "Jengibre encurtido", price: 800 },
                  { name: "Aguacate extra", price: 1500 }
                ]
              },
              { 
                id: "s2", 
                name: "Roll Spicy Tuna", 
                description: "At��n picante y aguacate", 
                price: 8490, 
                image: "🍣",
                sizes: [
                  { name: "6 piezas", priceModifier: 0 },
                  { name: "12 piezas", priceModifier: 6500 },
                  { name: "18 piezas", priceModifier: 11500 }
                ],
                extras: [
                  { name: "Extra picante", price: 800 },
                  { name: "Aguacate extra", price: 1500 },
                  { name: "Sésamo tostado", price: 600 },
                  { name: "Sriracha mayo", price: 1000 }
                ]
              }
            ]
          },
          {
            id: "nigiri-sashimi",
            name: "Nigiri & Sashimi",
            emoji: "🍱",
            items: [
              { 
                id: "s3", 
                name: "Nigiri Salmón", 
                description: "6 piezas de nigiri de salmón fresco", 
                price: 7790, 
                image: "🍱",
                sizes: [
                  { name: "6 piezas", priceModifier: 0 },
                  { name: "10 piezas", priceModifier: 4500 },
                  { name: "15 piezas", priceModifier: 7600 }
                ],
                extras: [
                  { name: "Salsa ponzu", price: 1000 },
                  { name: "Limón extra", price: 500 },
                  { name: "Jengibre encurtido", price: 800 },
                  { name: "Cebollín", price: 600 }
                ]
              },
              { 
                id: "s4", 
                name: "Combo Sashimi", 
                description: "Variedad de pescado fresco", 
                price: 13490, 
                image: "🍱",
                sizes: [
                  { name: "Pequeño (15 piezas)", priceModifier: 0 },
                  { name: "Mediano (25 piezas)", priceModifier: 7600 },
                  { name: "Grande (40 piezas)", priceModifier: 13900 }
                ],
                extras: [
                  { name: "Salsa de anguila", price: 1300 },
                  { name: "Wasabi premium", price: 1000 },
                  { name: "Edamame", price: 2200 },
                  { name: "Sopa miso", price: 1600 }
                ]
              }
            ]
          }
        ]
      },
      {
        id: "rest3",
        name: "Burger Palace",
        emoji: "🍔",
        description: "Hamburguesas gourmet con ingredientes premium",
        rating: "4.7 ⭐",
        category: "Hamburguesas",
        delivery: "20-30 min",
        phone: "1234567892",
        freeDelivery: true,
        hasPromo: true,
        priceRange: "$$",
        url: "burger-palace",
        address: "Av. Apoquindo 4567, Las Condes",
        socials: {
          instagram: "burgerpalace",
          facebook: "burgerpalaceofficial",
          twitter: "burgerpalace",
          tiktok: "burgerpalace"
        },
        schedule: {
          monday: { open: "10:00", close: "23:00" },
          tuesday: { open: "10:00", close: "23:00" },
          wednesday: { open: "10:00", close: "23:00" },
          thursday: { open: "10:00", close: "23:00" },
          friday: { open: "10:00", close: "01:00" },
          saturday: { open: "10:00", close: "01:00" },
          sunday: { open: "10:00", close: "23:00" }
        },
        menuCategories: [
          {
            id: "burgers-clasicas",
            name: "Burgers Clásicas",
            emoji: "🍔",
            items: [
              { 
                id: "b1", 
                name: "Classic Burger", 
                description: "Carne angus, lechuga, tomate y cebolla", 
                price: 6490, 
                image: "🍔",
                sizes: [
                  { name: "Simple", priceModifier: 0 },
                  { name: "Doble carne", priceModifier: 2500 },
                  { name: "Triple carne", priceModifier: 4400 }
                ],
                extras: [
                  { name: "Queso cheddar", price: 1000 },
                  { name: "Bacon", price: 1600 },
                  { name: "Huevo frito", price: 1300 },
                  { name: "Papas fritas", price: 1900 }
                ]
              },
              { 
                id: "b2", 
                name: "Bacon Cheese", 
                description: "Doble carne, bacon, queso cheddar", 
                price: 8690, 
                image: "🍔",
                sizes: [
                  { name: "Simple", priceModifier: 0 },
                  { name: "Doble carne", priceModifier: 2500 },
                  { name: "Triple carne", priceModifier: 4400 }
                ],
                extras: [
                  { name: "Bacon extra", price: 1600 },
                  { name: "Queso extra", price: 1000 },
                  { name: "Cebolla caramelizada", price: 1000 },
                  { name: "Aros de cebolla", price: 2200 }
                ]
              }
            ]
          },
          {
            id: "burgers-especiales",
            name: "Burgers Especiales",
            emoji: "⭐",
            items: [
              { 
                id: "b3", 
                name: "BBQ Special", 
                description: "Carne, bacon, cebolla caramelizada y BBQ", 
                price: 7990, 
                image: "��",
                sizes: [
                  { name: "Simple", priceModifier: 0 },
                  { name: "Doble carne", priceModifier: 2500 },
                  { name: "Triple carne", priceModifier: 4400 }
                ],
                extras: [
                  { name: "Salsa BBQ extra", price: 600 },
                  { name: "Jalapeños", price: 1000 },
                  { name: "Queso cheddar", price: 1000 },
                  { name: "Papas con queso", price: 2500 }
                ]
              },
              { 
                id: "b4", 
                name: "Veggie Burger", 
                description: "Hamburguesa vegetariana con guacamole", 
                price: 7290, 
                image: "🥗",
                sizes: [
                  { name: "Simple", priceModifier: 0 },
                  { name: "Doble", priceModifier: 1900 }
                ],
                extras: [
                  { name: "Guacamole extra", price: 1600 },
                  { name: "Queso vegano", price: 1300 },
                  { name: "Champiñones", price: 1300 },
                  { name: "Ensalada mixta", price: 2200 }
                ]
              }
            ]
          }
        ]
      },
      {
        id: "rest4",
        name: "Taco Loco",
        emoji: "🌮",
        description: "Auténtica comida mexicana con sabor casero",
        rating: "4.6 ⭐",
        category: "Mexicana",
        delivery: "25-35 min",
        phone: "1234567893",
        freeDelivery: false,
        hasPromo: false,
        priceRange: "$",
        url: "taco-loco",
        address: "Av. Italia 1520, Ñuñoa",
        socials: {
          instagram: "tacoloco",
          facebook: "tacolocoofficial"
        },
        schedule: {
          monday: { open: "11:00", close: "22:00" },
          tuesday: { open: "11:00", close: "22:00" },
          wednesday: { open: "11:00", close: "22:00" },
          thursday: { open: "11:00", close: "22:00" },
          friday: { open: "11:00", close: "23:00" },
          saturday: { open: "11:00", close: "23:00" },
          sunday: { open: "11:00", close: "22:00" }
        },
        menuCategories: [
          {
            id: "tacos-burritos",
            name: "Tacos & Burritos",
            emoji: "🌮",
            items: [
              { 
                id: "t1", 
                name: "Tacos al Pastor", 
                description: "3 tacos con cerdo marinado y piña", 
                price: 5490, 
                image: "🌮",
                sizes: [
                  { name: "3 tacos", priceModifier: 0 },
                  { name: "5 tacos", priceModifier: 2500 },
                  { name: "10 tacos", priceModifier: 6500 }
                ],
                extras: [
                  { name: "Guacamole", price: 1500 },
                  { name: "Pico de gallo", price: 1000 },
                  { name: "Queso fundido", price: 1200 },
                  { name: "Jalapeños", price: 800 }
                ]
              },
              { 
                id: "t2", 
                name: "Burrito Supreme", 
                description: "Burrito grande con carne, arroz y frijoles", 
                price: 7990, 
                image: "��",
                sizes: [
                  { name: "Normal", priceModifier: 0 },
                  { name: "Extra grande", priceModifier: 2000 },
                  { name: "Familiar", priceModifier: 4000 }
                ],
                extras: [
                  { name: "Queso extra", price: 1000 },
                  { name: "Crema agria", price: 1000 },
                  { name: "Guacamole", price: 1500 },
                  { name: "Chips y salsa", price: 2000 }
                ]
              }
            ]
          },
          {
            id: "antojitos",
            name: "Antojitos",
            emoji: "🧀",
            items: [
              { 
                id: "t3", 
                name: "Quesadillas", 
                description: "Tortilla con queso fundido y pollo", 
                price: 6490, 
                image: "🫓",
                sizes: [
                  { name: "Individual", priceModifier: 0 },
                  { name: "Grande", priceModifier: 2000 },
                  { name: "Familiar", priceModifier: 4000 }
                ],
                extras: [
                  { name: "Pollo extra", price: 1500 },
                  { name: "Champiñones", price: 1000 },
                  { name: "Pimientos", price: 1000 },
                  { name: "Guacamole", price: 1500 }
                ]
              },
              { 
                id: "t4", 
                name: "Nachos Especiales", 
                description: "Nachos con guacamole, queso y jalapeños", 
                price: 6990, 
                image: "🧀",
                sizes: [
                  { name: "Individual", priceModifier: 0 },
                  { name: "Para compartir", priceModifier: 3500 },
                  { name: "Familiar", priceModifier: 6000 }
                ],
                extras: [
                  { name: "Carne molida", price: 2000 },
                  { name: "Pollo desmenuzado", price: 2000 },
                  { name: "Jalapeños extra", price: 1000 },
                  { name: "Guacamole extra", price: 1500 }
                ]
              }
            ]
          }
        ]
      },
      {
        id: "rest5",
        name: "Guiapp",
        emoji: "🍦",
        description: "Los helados más cremosos y deliciosos de la ciudad",
        rating: "4.9 ⭐",
        category: "Helados",
        delivery: "15-25 min",
        phone: "1234567894",
        freeDelivery: true,
        hasPromo: true,
        priceRange: "$$",
        url: "guiapp",
        address: "Av. Vitacura 5789, Vitacura",
        socials: {
          instagram: "guiapphelados",
          facebook: "guiapphelados",
          tiktok: "guiapphelados"
        },
        schedule: {
          monday: { open: "12:00", close: "22:00" },
          tuesday: { open: "12:00", close: "22:00" },
          wednesday: { open: "12:00", close: "22:00" },
          thursday: { open: "12:00", close: "22:00" },
          friday: { open: "12:00", close: "23:30" },
          saturday: { open: "11:00", close: "23:30" },
          sunday: { open: "11:00", close: "22:00" }
        },
        menuCategories: [
          {
            id: "helados-clasicos",
            name: "Helados Clásicos",
            emoji: "���",
            items: [
              { 
                id: "h1", 
                name: "Vainilla Premium", 
                description: "Helado de vainilla natural con esencia de Madagascar", 
                price: 2990, 
                image: "🍦",
                sizes: [
                  { name: "1 bola", priceModifier: 0 },
                  { name: "2 bolas", priceModifier: 2000 },
                  { name: "3 bolas", priceModifier: 3500 },
                  { name: "Pote 1/4 kg", priceModifier: 4500 }
                ],
                extras: [
                  { name: "Barquillo extra", price: 500 },
                  { name: "Chispas de chocolate", price: 800 },
                  { name: "Salsa de caramelo", price: 1000 },
                  { name: "Crema chantilly", price: 1200 }
                ]
              },
              { 
                id: "h2", 
                name: "Chocolate Belga", 
                description: "Intenso helado de chocolate importado de Bélgica", 
                price: 3290, 
                image: "🍫",
                sizes: [
                  { name: "1 bola", priceModifier: 0 },
                  { name: "2 bolas", priceModifier: 2000 },
                  { name: "3 bolas", priceModifier: 3500 },
                  { name: "Pote 1/4 kg", priceModifier: 4500 }
                ],
                extras: [
                  { name: "Trocitos de brownie", price: 1500 },
                  { name: "Salsa de chocolate", price: 1000 },
                  { name: "Chips de chocolate", price: 1000 },
                  { name: "Maní confitado", price: 1200 }
                ]
              },
              { 
                id: "h3", 
                name: "Frutilla Natural", 
                description: "Helado con frutillas frescas de temporada", 
                price: 3190, 
                image: "🍓",
                sizes: [
                  { name: "1 bola", priceModifier: 0 },
                  { name: "2 bolas", priceModifier: 2000 },
                  { name: "3 bolas", priceModifier: 3500 },
                  { name: "Pote 1/4 kg", priceModifier: 4500 }
                ],
                extras: [
                  { name: "Frutillas frescas", price: 1500 },
                  { name: "Salsa de frutilla", price: 1000 },
                  { name: "Crema chantilly", price: 1200 },
                  { name: "Mermelada casera", price: 1300 }
                ]
              }
            ]
          },
          {
            id: "helados-especiales",
            name: "Helados Especiales",
            emoji: "⭐",
            items: [
              { 
                id: "h4", 
                name: "Cookies & Cream", 
                description: "Helado de vainilla con trozos de galleta Oreo", 
                price: 3590, 
                image: "🍪",
                sizes: [
                  { name: "1 bola", priceModifier: 0 },
                  { name: "2 bolas", priceModifier: 2000 },
                  { name: "3 bolas", priceModifier: 3500 },
                  { name: "Pote 1/4 kg", priceModifier: 4500 }
                ],
                extras: [
                  { name: "Galletas Oreo extra", price: 1500 },
                  { name: "Salsa de chocolate", price: 1000 },
                  { name: "Crema chantilly", price: 1200 },
                  { name: "Brownie", price: 1800 }
                ]
              },
              { 
                id: "h5", 
                name: "Dulce de Leche", 
                description: "Helado artesanal de dulce de leche casero", 
                price: 3390, 
                image: "🍮",
                sizes: [
                  { name: "1 bola", priceModifier: 0 },
                  { name: "2 bolas", priceModifier: 2000 },
                  { name: "3 bolas", priceModifier: 3500 },
                  { name: "Pote 1/4 kg", priceModifier: 4500 }
                ],
                extras: [
                  { name: "Dulce de leche extra", price: 1300 },
                  { name: "Nueces caramelizadas", price: 1500 },
                  { name: "Merengue", price: 1000 },
                  { name: "Salsa de caramelo", price: 1000 }
                ]
              },
              { 
                id: "h6", 
                name: "Menta Granizada", 
                description: "Refrescante helado de menta con chips de chocolate", 
                price: 3490, 
                image: "��",
                sizes: [
                  { name: "1 bola", priceModifier: 0 },
                  { name: "2 bolas", priceModifier: 2000 },
                  { name: "3 bolas", priceModifier: 3500 },
                  { name: "Pote 1/4 kg", priceModifier: 4500 }
                ],
                extras: [
                  { name: "Chips de chocolate extra", price: 1200 },
                  { name: "Salsa de menta", price: 1000 },
                  { name: "Crocante de chocolate", price: 1300 },
                  { name: "Hojas de menta fresca", price: 800 }
                ]
              }
            ]
          },
          {
            id: "copas-especiales",
            name: "Copas & Batidos",
            emoji: "���",
            items: [
              { 
                id: "h7", 
                name: "Copa Guiapp", 
                description: "3 bolas de helado, frutas, salsa y crema", 
                price: 5990, 
                image: "🍨",
                sizes: [
                  { name: "Copa individual", priceModifier: 0 },
                  { name: "Copa grande", priceModifier: 3000 },
                  { name: "Copa familiar", priceModifier: 6000 }
                ],
                extras: [
                  { name: "Bola extra", price: 2000 },
                  { name: "Frutas frescas extra", price: 1800 },
                  { name: "Wafer", price: 800 },
                  { name: "Cerezas al marrasquino", price: 1000 }
                ]
              },
              { 
                id: "h8", 
                name: "Milkshake Tradicional", 
                description: "Batido cremoso con helado y leche", 
                price: 4490, 
                image: "🥤",
                sizes: [
                  { name: "300ml", priceModifier: 0 },
                  { name: "500ml", priceModifier: 1500 },
                  { name: "700ml", priceModifier: 2500 }
                ],
                extras: [
                  { name: "Shot de caramelo", price: 1000 },
                  { name: "Shot de chocolate", price: 1000 },
                  { name: "Crema chantilly", price: 1200 },
                  { name: "Galletas trituradas", price: 1000 }
                ]
              },
              { 
                id: "h9", 
                name: "Sundae de Chocolate", 
                description: "Helado con salsa de chocolate caliente y maní", 
                price: 4790, 
                image: "🍫",
                sizes: [
                  { name: "Regular", priceModifier: 0 },
                  { name: "Grande", priceModifier: 2000 },
                  { name: "Extra grande", priceModifier: 3500 }
                ],
                extras: [
                  { name: "Brownie caliente", price: 2000 },
                  { name: "Salsa extra", price: 1000 },
                  { name: "Maní extra", price: 1000 },
                  { name: "Cereza", price: 800 }
                ]
              }
            ]
          },
          {
            id: "paletas-postres",
            name: "Paletas & Postres",
            emoji: "🍡",
            items: [
              { 
                id: "h10", 
                name: "Paleta de Chocolate", 
                description: "Paleta cubierta de chocolate con almendras", 
                price: 2490, 
                image: "🍡",
                sizes: [
                  { name: "1 paleta", priceModifier: 0 },
                  { name: "3 paletas", priceModifier: 4500 },
                  { name: "6 paletas", priceModifier: 8000 }
                ],
                extras: [
                  { name: "Cobertura extra", price: 800 },
                  { name: "Almendras extra", price: 1000 },
                  { name: "Confites", price: 900 }
                ]
              },
              { 
                id: "h11", 
                name: "Torta Helada", 
                description: "Porción de torta helada multicapa", 
                price: 3990, 
                image: "🎂",
                sizes: [
                  { name: "1 porción", priceModifier: 0 },
                  { name: "2 porciones", priceModifier: 3500 },
                  { name: "Torta completa (8 porciones)", priceModifier: 22000 }
                ],
                extras: [
                  { name: "Salsa de chocolate", price: 1000 },
                  { name: "Frutas frescas", price: 1500 },
                  { name: "Vela", price: 500 }
                ]
              },
              { 
                id: "h12", 
                name: "Sándwich de Helado", 
                description: "Helado entre dos galletas crujientes", 
                price: 2790, 
                image: "🍪",
                sizes: [
                  { name: "1 sándwich", priceModifier: 0 },
                  { name: "3 sándwiches", priceModifier: 5000 },
                  { name: "6 sándwiches", priceModifier: 9000 }
                ],
                extras: [
                  { name: "Cobertura de chocolate", price: 1000 },
                  { name: "Chips de colores", price: 800 },
                  { name: "Nueces", price: 1200 }
                ]
              }
            ]
          }
        ]
      }
    ];

    // Estado de la aplicación
    let searchQuery = '';
    let cart = [];
    let orders = JSON.parse(localStorage.getItem('orders') || '[]');
    let currentRestaurant = null;
    let currentCategory = 'all';
    let currentSlide = 0;
    let sliderInterval = null;
    let deliveryType = 'pickup';
    const DELIVERY_FEE = 2500;
    let selectedLocation = 'Osorno';
    let activeFilters = {
      freeDelivery: false,
      hasPromo: false,
      priceRange: null // null, "$", "$$", "$$$"
    };

    function toggleLocationMenu() {
      const button = document.getElementById('location-button');
      const menu = document.getElementById('location-menu');
      
      button.classList.toggle('active');
      menu.classList.toggle('show');
    }

    function selectLocation(location) {
      selectedLocation = location;
      
      document.getElementById('location-selected').textContent = location;
      
      document.querySelectorAll('.location-menu-item').forEach(item => {
        item.classList.remove('selected');
      });
      event.target.closest('.location-menu-item').classList.add('selected');
      
      toggleLocationMenu();
      
      showToast(`📍 Ubicación: ${location}`);
    }

    // Cerrar el menú al hacer clic fuera
    document.addEventListener('click', function(event) {
      const dropdown = document.querySelector('.location-dropdown');
      const button = document.getElementById('location-button');
      const menu = document.getElementById('location-menu');
      
      if (dropdown && button && menu) {
        if (!dropdown.contains(event.target)) {
          button.classList.remove('active');
          menu.classList.remove('show');
        }
      }
    });

    // Datos del slider
    const slides = [
      {
        emoji: '🍕',
        title: '¡Prueba Nuestras Pizzas!',
        description: 'Ingredientes frescos y masa artesanal',
        gradient: 'linear-gradient(135deg, #667eea 0%, #764ba2 100%)',
        action: () => filterByCategory('Pizza')
      },
      {
        emoji: '🍣',
        title: 'Sushi Fresco del Día',
        description: 'Auténtica cocina japonesa',
        gradient: 'linear-gradient(135deg, #f093fb 0%, #f5576c 100%)',
        action: () => filterByCategory('Japonesa')
      },
      {
        emoji: '🍔',
        title: 'Hamburguesas Gourmet',
        description: 'Carne premium y sabores únicos',
        gradient: 'linear-gradient(135deg, #4facfe 0%, #00f2fe 100%)',
        action: () => filterByCategory('Hamburguesas')
      },
      {
        emoji: '🌮',
        title: 'Sabor Mexicano Auténtico',
        description: 'Tacos y burritos tradicionales',
        gradient: 'linear-gradient(135deg, #43e97b 0%, #38f9d7 100%)',
        action: () => filterByCategory('Mexicana')
      },
      {
        emoji: '🎉',
        title: '¡Ofertas Especiales!',
        description: 'Descubre nuestros restaurantes destacados',
        gradient: 'linear-gradient(135deg, #fa709a 0%, #fee140 100%)',
        action: () => showView('restaurants')
      }
    ];

    function isRestaurantOpen(restaurant) {
      return { isOpen: true, message: "Abierto 24/7" };
    }

    function getScheduleText(restaurant) {
      const dayNames = {
        monday: 'Lunes',
        tuesday: 'Martes',
        wednesday: 'Miércoles',
        thursday: 'Jueves',
        friday: 'Viernes',
        saturday: 'Sábado',
        sunday: 'Domingo'
      };

      const scheduleId = `schedule-${restaurant.id}`;

      let scheduleHTML = '<div style="margin-top: 16px; padding-top: 16px; border-top: 1px solid #e4e6eb;">';
      scheduleHTML += `
        <button onclick="toggleSchedule('${scheduleId}')" style="background: #f0f2f5; border: none; padding: 12px 16px; border-radius: 8px; cursor: pointer; width: 100%; display: flex; justify-content: space-between; align-items: center; font-size: 17px; font-weight: 700; color: #050505; transition: background 0.2s;">
          <span>⏰ Horarios</span>
          <span id="${scheduleId}-icon" style="font-size: 20px; transition: transform 0.3s;">▼</span>
        </button>
      `;
      scheduleHTML += `<div id="${scheduleId}" style="display: none; margin-top: 12px; padding: 0 8px;">`;
      scheduleHTML += '<div style="display: grid; gap: 8px;">';

      for (const [day, dayName] of Object.entries(dayNames)) {
        const schedule = restaurant.schedule[day];
        if (schedule) {
          scheduleHTML += `
            <div style="display: flex; justify-content: space-between; font-size: 15px; color: #65676b;">
              <span style="font-weight: 600;">${dayName}</span>
              <span>${schedule.open} - ${schedule.close}</span>
            </div>
          `;
        } else {
          scheduleHTML += `
            <div style="display: flex; justify-content: space-between; font-size: 15px; color: #65676b;">
              <span style="font-weight: 600;">${dayName}</span>
              <span style="color: #fa383e;">Cerrado</span>
            </div>
          `;
        }
      }

      scheduleHTML += '</div></div></div>';
      return scheduleHTML;
    }

    function toggleSchedule(scheduleId) {
      const scheduleDiv = document.getElementById(scheduleId);
      const icon = document.getElementById(`${scheduleId}-icon`);
      
      if (scheduleDiv.style.display === 'none') {
        scheduleDiv.style.display = 'block';
        icon.style.transform = 'rotate(180deg)';
      } else {
        scheduleDiv.style.display = 'none';
        icon.style.transform = 'rotate(0deg)';
      }
    }

    function toggleFilter(filterType) {
      if (filterType === 'freeDelivery') {
        activeFilters.freeDelivery = !activeFilters.freeDelivery;
      } else if (filterType === 'hasPromo') {
        activeFilters.hasPromo = !activeFilters.hasPromo;
      } else if (filterType.startsWith('price-')) {
        const priceRange = filterType.replace('price-', '');
        activeFilters.priceRange = activeFilters.priceRange === priceRange ? null : priceRange;
      }
      
      updateFilterChips();
      renderRestaurants();
    }

    function updateFilterChips() {
      const freeDeliveryChip = document.getElementById('filter-free-delivery');
      const promoChip = document.getElementById('filter-promo');
      const price1Chip = document.getElementById('filter-price-1');
      const price2Chip = document.getElementById('filter-price-2');
      const price3Chip = document.getElementById('filter-price-3');
      
      if (freeDeliveryChip) {
        freeDeliveryChip.classList.toggle('active', activeFilters.freeDelivery);
      }
      if (promoChip) {
        promoChip.classList.toggle('active', activeFilters.hasPromo);
      }
      if (price1Chip) {
        price1Chip.classList.toggle('active', activeFilters.priceRange === '$');
      }
      if (price2Chip) {
        price2Chip.classList.toggle('active', activeFilters.priceRange === '$$');
      }
      if (price3Chip) {
        price3Chip.classList.toggle('active', activeFilters.priceRange === '$$$');
      }
    }

    function filterByCategory(category) {
      currentCategory = category;
      searchQuery = '';
      document.getElementById('search-input').value = '';
      document.getElementById('clear-search').style.display = 'none';
      
      document.querySelectorAll('.category-item').forEach(item => {
        item.classList.remove('active');
      });
      event.target.closest('.category-item').classList.add('active');
      
      renderRestaurants();
    }

    function handleSearch() {
      const input = document.getElementById('search-input');
      searchQuery = input.value.toLowerCase().trim();
      
      const clearBtn = document.getElementById('clear-search');
      clearBtn.style.display = searchQuery ? 'block' : 'none';
      
      if (searchQuery) {
        document.querySelectorAll('.category-item').forEach(item => {
          item.classList.remove('active');
        });
      }
      
      renderRestaurants();
    }

    function clearSearch() {
      searchQuery = '';
      document.getElementById('search-input').value = '';
      document.getElementById('clear-search').style.display = 'none';
      currentCategory = 'all';
      
      document.querySelectorAll('.category-item').forEach((item, index) => {
        item.classList.toggle('active', index === 0);
      });
      
      renderRestaurants();
    }

    function initSlider() {
      const track = document.getElementById('slider-track');
      const dotsContainer = document.getElementById('slider-dots');

      track.innerHTML = slides.map((slide, index) => `
        <div class="slide" style="background: ${slide.gradient}">
          <div class="slide-content">
            <div class="slide-emoji">${slide.emoji}</div>
            <h2 class="slide-title">${slide.title}</h2>
            <p class="slide-description">${slide.description}</p>
            <button class="slide-cta" onclick="handleSlideAction(${index})">Ver Más</button>
          </div>
        </div>
      `).join('');

      dotsContainer.innerHTML = slides.map((_, index) => `
        <button class="slider-dot ${index === 0 ? 'active' : ''}" onclick="goToSlide(${index})"></button>
      `).join('');

      startAutoSlide();
    }

    function updateSlider() {
      const track = document.getElementById('slider-track');
      const dots = document.querySelectorAll('.slider-dot');
      
      track.style.transform = `translateX(-${currentSlide * 100}%)`;
      
      dots.forEach((dot, index) => {
        dot.classList.toggle('active', index === currentSlide);
      });
    }

    function nextSlide() {
      currentSlide = (currentSlide + 1) % slides.length;
      updateSlider();
      resetAutoSlide();
    }

    function goToSlide(index) {
      currentSlide = index;
      updateSlider();
      resetAutoSlide();
    }

    function handleSlideAction(index) {
      if (slides[index] && slides[index].action) {
        slides[index].action();
      }
    }

    function startAutoSlide() {
      sliderInterval = setInterval(() => {
        nextSlide();
      }, 3000);
    }

    function resetAutoSlide() {
      clearInterval(sliderInterval);
      startAutoSlide();
    }

    function stopAutoSlide() {
      clearInterval(sliderInterval);
    }

    function init() {
      initSlider();
      renderRestaurants();
      updateCartBadge();
      setupNavigation();
      handleHashNavigation();
      
      window.addEventListener('hashchange', handleHashNavigation);
      
      document.addEventListener('visibilitychange', () => {
        if (document.hidden) {
          stopAutoSlide();
        } else {
          startAutoSlide();
        }
      });
    }

    function handleHashNavigation() {
      const hash = window.location.hash.slice(1);
      if (hash) {
        const restaurant = restaurants.find(r => r.url === hash);
        if (restaurant) {
          showRestaurant(restaurant.id);
        }
      }
    }

    function renderRestaurants() {
      const grid = document.getElementById('restaurant-grid');
      
      let filteredRestaurants = [];
      
      if (searchQuery) {
        filteredRestaurants = restaurants.filter(restaurant => {
          const nameMatch = restaurant.name.toLowerCase().includes(searchQuery);
          const descriptionMatch = restaurant.description.toLowerCase().includes(searchQuery);
          const categoryMatch = restaurant.category.toLowerCase().includes(searchQuery);
          
          let menuMatch = false;
          if (restaurant.menuCategories) {
            menuMatch = restaurant.menuCategories.some(category => 
              category.items.some(item => 
                item.name.toLowerCase().includes(searchQuery) || 
                item.description.toLowerCase().includes(searchQuery)
              )
            );
          } else if (restaurant.menu) {
            menuMatch = restaurant.menu.some(item => 
              item.name.toLowerCase().includes(searchQuery) || 
              item.description.toLowerCase().includes(searchQuery)
            );
          }
          
          return nameMatch || descriptionMatch || categoryMatch || menuMatch;
        });
      } else {
        filteredRestaurants = currentCategory === 'all' 
          ? restaurants 
          : restaurants.filter(r => r.category === currentCategory);
      }

      // Aplicar filtros adicionales
      if (activeFilters.freeDelivery) {
        filteredRestaurants = filteredRestaurants.filter(r => r.freeDelivery === true);
      }
      if (activeFilters.hasPromo) {
        filteredRestaurants = filteredRestaurants.filter(r => r.hasPromo === true);
      }
      if (activeFilters.priceRange) {
        filteredRestaurants = filteredRestaurants.filter(r => r.priceRange === activeFilters.priceRange);
      }
      
      setTimeout(() => {
        if (filteredRestaurants.length === 0) {
          grid.innerHTML = `
            <div style="grid-column: 1 / -1; text-align: center; padding: 60px 20px; color: #65676b;">
              <div style="font-size: 64px; margin-bottom: 16px; opacity: 0.5;">����</div>
              <p style="font-size: 17px; font-weight: 600;">No hay restaurantes en esta categoría</p>
            </div>
          `;
          return;
        }

        grid.innerHTML = filteredRestaurants.map(restaurant => {
          const status = isRestaurantOpen(restaurant);
          const statusStyle = status.isOpen 
            ? 'background: #d4edda; color: #155724; padding: 4px 8px; border-radius: 4px; font-size: 13px; font-weight: 600;'
            : 'background: #f8d7da; color: #721c24; padding: 4px 8px; border-radius: 4px; font-size: 13px; font-weight: 600;';
          
          let badges = '';
          if (restaurant.freeDelivery) {
            badges += '<span style="background: #d4edda; color: #155724; padding: 4px 8px; border-radius: 4px; font-size: 12px; font-weight: 600; margin-right: 4px;">🚚 Envío Gratis</span>';
          }
          if (restaurant.hasPromo) {
            badges += '<span style="background: #fff3cd; color: #856404; padding: 4px 8px; border-radius: 4px; font-size: 12px; font-weight: 600; margin-right: 4px;">🏷️ Promo</span>';
          }
          
          return `
            <div class="restaurant-card" onclick="showRestaurant('${restaurant.id}')">
              <div class="restaurant-banner">
                <span class="category-badge">${restaurant.category}</span>
                ${restaurant.emoji}
                <div class="restaurant-profile-pic">${restaurant.emoji}</div>
              </div>
              <div class="restaurant-info">
                <h3 class="restaurant-name">${restaurant.name}</h3>
                <div class="restaurant-meta">
                  <span class="restaurant-rating">${restaurant.rating}</span>
                  <span>•</span>
                  <span>���️ ${restaurant.delivery}</span>
                  <span>•</span>
                  <span>${restaurant.priceRange}</span>
                </div>
                <div style="margin-top: 8px;">
                  <span style="${statusStyle}">${status.isOpen ? '🟢 ' : '🔴 '}${status.message}</span>
                </div>
                ${badges ? `<div style="margin-top: 8px;">${badges}</div>` : ''}
              </div>
            </div>
          `;
        }).join('');
      }, 300);
    }

    function showRestaurant(restaurantId) {
      currentRestaurant = restaurants.find(r => r.id === restaurantId);
      if (!currentRestaurant) return;

      window.location.hash = currentRestaurant.url;

      const status = isRestaurantOpen(currentRestaurant);

      const banner = document.getElementById('profile-banner');
      banner.innerHTML = `
        <div class="profile-top-actions">
          <button class="share-btn" onclick="shareRestaurant()" id="share-restaurant-btn">
            <span>��</span>
            Compartir
          </button>
          <button class="back-btn" onclick="showView('restaurants')">← Volver</button>
        </div>
        ${currentRestaurant.emoji}
      `;
      
      let socialHTML = '';
      if (currentRestaurant.socials) {
        socialHTML = '<div class="social-links">';
        
        if (currentRestaurant.socials.instagram) {
          socialHTML += `
            <a href="https://instagram.com/${currentRestaurant.socials.instagram}" 
               target="_blank" 
               rel="noopener noreferrer" 
               class="social-icon instagram"
               title="Instagram">
              <svg width="20" height="20" viewBox="0 0 24 24" fill="currentColor">
                <path d="M12 2.163c3.204 0 3.584.012 4.85.07 3.252.148 4.771 1.691 4.919 4.919.058 1.265.069 1.645.069 4.849 0 3.205-.012 3.584-.069 4.849-.149 3.225-1.664 4.771-4.919 4.919-1.266.058-1.644.07-4.85.07-3.204 0-3.584-.012-4.849-.07-3.26-.149-4.771-1.699-4.919-4.92-.058-1.265-.07-1.644-.07-4.849 0-3.204.013-3.583.07-4.849.149-3.227 1.664-4.771 4.919-4.919 1.266-.057 1.645-.069 4.849-.069zm0-2.163c-3.259 0-3.667.014-4.947.072-4.358.2-6.78 2.618-6.98 6.98-.059 1.281-.073 1.689-.073 4.948 0 3.259.014 3.668.072 4.948.2 4.358 2.618 6.78 6.98 6.98 1.281.058 1.689.072 4.948.072 3.259 0 3.668-.014 4.948-.072 4.354-.2 6.782-2.618 6.979-6.98.059-1.28.073-1.689.073-4.948 0-3.259-.014-3.667-.072-4.947-.196-4.354-2.617-6.78-6.979-6.98-1.281-.059-1.69-.073-4.949-.073zm0 5.838c-3.403 0-6.162 2.759-6.162 6.162s2.759 6.163 6.162 6.163 6.162-2.759 6.162-6.163c0-3.403-2.759-6.162-6.162-6.162zm0 10.162c-2.209 0-4-1.79-4-4 0-2.209 1.791-4 4-4s4 1.791 4 4c0 2.21-1.791 4-4 4zm6.406-11.845c-.796 0-1.441.645-1.441 1.44s.645 1.44 1.441 1.44c.795 0 1.439-.645 1.439-1.44s-.644-1.44-1.439-1.44z"/>
              </svg>
            </a>
          `;
        }
        
        if (currentRestaurant.socials.facebook) {
          socialHTML += `
            <a href="https://facebook.com/${currentRestaurant.socials.facebook}" 
               target="_blank" 
               rel="noopener noreferrer" 
               class="social-icon facebook"
               title="Facebook">
              <svg width="20" height="20" viewBox="0 0 24 24" fill="currentColor">
                <path d="M24 12.073c0-6.627-5.373-12-12-12s-12 5.373-12 12c0 5.99 4.388 10.954 10.125 11.854v-8.385H7.078v-3.47h3.047V9.43c0-3.007 1.792-4.669 4.533-4.669 1.312 0 2.686.235 2.686.235v2.953H15.83c-1.491 0-1.956.925-1.956 1.874v2.25h3.328l-.532 3.47h-2.796v8.385C19.612 23.027 24 18.062 24 12.073z"/>
              </svg>
            </a>
          `;
        }
        
        if (currentRestaurant.socials.twitter) {
          socialHTML += `
            <a href="https://twitter.com/${currentRestaurant.socials.twitter}" 
               target="_blank" 
               rel="noopener noreferrer" 
               class="social-icon twitter"
               title="Twitter">
              <svg width="20" height="20" viewBox="0 0 24 24" fill="currentColor">
                <path d="M23.953 4.57a10 10 0 01-2.825.775 4.958 4.958 0 002.163-2.723c-.951.555-2.005.959-3.127 1.184a4.92 4.92 0 00-8.384 4.482C7.69 8.095 4.067 6.13 1.64 3.162a4.822 4.822 0 00-.666 2.475c0 1.71.87 3.213 2.188 4.096a4.904 4.904 0 01-2.228-.616v.06a4.923 4.923 0 003.946 4.827 4.996 4.996 0 01-2.212.085 4.936 4.936 0 004.604 3.417 9.867 9.867 0 01-6.102 2.105c-.39 0-.779-.023-1.17-.067a13.995 13.995 0 007.557 2.209c9.053 0 13.998-7.496 13.998-13.985 0-.21 0-.42-.015-.63A9.935 9.935 0 0024 4.59z"/>
              </svg>
            </a>
          `;
        }
        
        if (currentRestaurant.socials.tiktok) {
          socialHTML += `
            <a href="https://tiktok.com/@${currentRestaurant.socials.tiktok}" 
               target="_blank" 
               rel="noopener noreferrer" 
               class="social-icon tiktok"
               title="TikTok">
              <svg width="20" height="20" viewBox="0 0 24 24" fill="currentColor">
                <path d="M19.59 6.69a4.83 4.83 0 01-3.77-4.25V2h-3.45v13.67a2.89 2.89 0 01-5.2 1.74 2.89 2.89 0 012.31-4.64 2.93 2.93 0 01.88.13V9.4a6.84 6.84 0 00-1-.05A6.33 6.33 0 005 20.1a6.34 6.34 0 0010.86-4.43v-7a8.16 8.16 0 004.77 1.52v-3.4a4.85 4.85 0 01-1-.1z"/>
              </svg>
            </a>
          `;
        }
        
        socialHTML += '</div>';
      }
      
      const avatarContainer = document.querySelector('.profile-avatar-container');
      avatarContainer.innerHTML = `
        <div class="profile-avatar">${currentRestaurant.emoji}</div>
        ${socialHTML}
      `;
      document.getElementById('profile-name').textContent = currentRestaurant.name;
      
      const statusStyle = status.isOpen 
        ? 'background: #d4edda; color: #155724; padding: 6px 12px; border-radius: 6px; font-size: 15px; font-weight: 600;'
        : 'background: #f8d7da; color: #721c24; padding: 6px 12px; border-radius: 6px; font-size: 15px; font-weight: 600;';
      
      document.getElementById('profile-rating').innerHTML = `<span style="${statusStyle}">${status.isOpen ? '🟢 ' : '🔴 '}${status.message}</span>`;
      document.getElementById('profile-category').textContent = `${currentRestaurant.rating} • ⏱️ ${currentRestaurant.delivery}`;
      document.getElementById('profile-delivery').innerHTML = currentRestaurant.address ? `📍 ${currentRestaurant.address}` : '';
      
      const descriptionContainer = document.getElementById('profile-description');
      descriptionContainer.innerHTML = currentRestaurant.description + getScheduleText(currentRestaurant);

      const menuSection = document.getElementById('menu-section');
      
      let menuHTML = '<h3>Menú</h3>';
      menuHTML += !status.isOpen ? '<div style="background: #fff3cd; color: #856404; padding: 12px 16px; border-radius: 8px; margin-bottom: 16px; font-size: 15px; font-weight: 600;">��️ Restaurante cerrado - Los pedidos no están disponibles</div>' : '';
      
      if (currentRestaurant.menuCategories && currentRestaurant.menuCategories.length > 0) {
        menuHTML += `
          <div class="categories-container" style="margin-bottom: 20px;">
            <div class="categories-scroll" id="menu-categories-scroll">
              ${currentRestaurant.menuCategories.map((cat, index) => `
                <div class="category-item ${index === 0 ? 'active' : ''}" onclick="filterMenuCategory('${cat.id}')">
                  <div class="category-icon">${cat.emoji}</div>
                  <span class="category-label">${cat.name}</span>
                </div>
              `).join('')}
            </div>
          </div>
        `;
        
        currentRestaurant.menuCategories.forEach((category, catIndex) => {
          menuHTML += `
            <div class="menu-category-section" id="menu-cat-${category.id}" style="${catIndex === 0 ? '' : 'display: none;'}">
              <div class="menu-grid">
                ${category.items.map(item => `
                  <div class="menu-item">
                    <div class="item-image">${item.image}</div>
                    <div class="menu-item-content">
                      <div class="item-header">
                        <h4 class="item-name">${item.name}</h4>
                        <span class="item-price">Desde $${item.price.toLocaleString('es-CL')}</span>
                      </div>
                      <p class="item-description">${item.description}</p>
                      <button class="add-to-cart" onclick="openCustomizationModal('${currentRestaurant.id}', '${item.id}', '${category.id}')" ${!status.isOpen ? 'disabled' : ''}>
                        ${status.isOpen ? 'Personalizar y agregar' : 'No disponible'}
                      </button>
                    </div>
                  </div>
                `).join('')}
              </div>
            </div>
          `;
        });
      } else if (currentRestaurant.menu) {
        menuHTML += `
          <div class="menu-grid">
            ${currentRestaurant.menu.map(item => `
              <div class="menu-item">
                <div class="item-image">${item.image}</div>
                <div class="menu-item-content">
                  <div class="item-header">
                    <h4 class="item-name">${item.name}</h4>
                    <span class="item-price">Desde $${item.price.toLocaleString('es-CL')}</span>
                  </div>
                  <p class="item-description">${item.description}</p>
                  <button class="add-to-cart" onclick="openCustomizationModal('${currentRestaurant.id}', '${item.id}')" ${!status.isOpen ? 'disabled' : ''}>
                    ${status.isOpen ? 'Personalizar y agregar' : 'No disponible'}
                  </button>
                </div>
              </div>
            `).join('')}
          </div>
        `;
      }
      
      menuSection.innerHTML = menuHTML;

      showView('profile');
    }

    function filterMenuCategory(categoryId) {
      document.querySelectorAll('#menu-categories-scroll .category-item').forEach(item => {
        item.classList.remove('active');
      });
      event.target.closest('.category-item').classList.add('active');
      
      document.querySelectorAll('.menu-category-section').forEach(section => {
        section.style.display = 'none';
      });
      document.getElementById(`menu-cat-${categoryId}`).style.display = 'block';
    }

    function openCustomizationModal(restaurantId, itemId, categoryId) {
      const restaurant = restaurants.find(r => r.id === restaurantId);
      
      let item = null;
      if (restaurant.menuCategories) {
        for (const category of restaurant.menuCategories) {
          item = category.items.find(i => i.id === itemId);
          if (item) break;
        }
      } else if (restaurant.menu) {
        item = restaurant.menu.find(i => i.id === itemId);
      }

      if (!item) return;

      const modalHTML = `
        <div class="modal-overlay" id="customization-modal" onclick="closeModalOnOverlay(event)">
          <div class="modal-content">
            <div class="modal-header">
              <h3 class="modal-title">${item.name}</h3>
              <button class="modal-close" onclick="closeCustomizationModal()">✕</button>
            </div>
            <div class="modal-body">
              <div class="modal-section">
                <h4 class="modal-section-title">Elige el tamaño</h4>
                <div class="size-options" id="size-options">
                  ${item.sizes.map((size, index) => `
                    <div class="size-option ${index === 0 ? 'selected' : ''}" data-size-index="${index}" onclick="selectSize('${itemId}', ${index})">
                      <span class="size-option-name">${size.name}</span>
                      <span class="size-option-price">$${(item.price + size.priceModifier).toLocaleString('es-CL')}</span>
                    </div>
                  `).join('')}
                </div>
              </div>

              <div class="modal-section">
                <h4 class="modal-section-title">Agregados opcionales</h4>
                <div class="extras-list" id="extras-list">
                  ${item.extras.map((extra, index) => `
                    <div class="extra-option" data-extra-index="${index}" onclick="toggleExtra('${itemId}', ${index})">
                      <div class="extra-option-left">
                        <div class="extra-checkbox" id="extra-checkbox-${index}"></div>
                        <span class="extra-option-name">${extra.name}</span>
                      </div>
                      <span class="extra-option-price">+$${extra.price.toLocaleString('es-CL')}</span>
                    </div>
                  `).join('')}
                </div>
              </div>
            </div>
            <div class="modal-footer">
              <div class="modal-total" id="modal-total">$${item.price.toLocaleString('es-CL')}</div>
              <button class="modal-add-btn" onclick="addCustomizedItemToCart('${restaurantId}', '${itemId}')">
                <span style="font-size: 20px;">🛒</span>
                Agregar al carrito
              </button>
            </div>
          </div>
        </div>
      `;

      document.body.insertAdjacentHTML('beforeend', modalHTML);
      
      window.currentCustomization = {
        itemId: itemId,
        selectedSize: 0,
        selectedExtras: []
      };
    }

    function closeModalOnOverlay(event) {
      if (event.target.classList.contains('modal-overlay')) {
        closeCustomizationModal();
      }
    }

    function closeCustomizationModal() {
      const modal = document.getElementById('customization-modal');
      if (modal) {
        modal.remove();
      }
      window.currentCustomization = null;
    }

    function selectSize(itemId, sizeIndex) {
      window.currentCustomization.selectedSize = sizeIndex;
      
      document.querySelectorAll('.size-option').forEach((option, index) => {
        option.classList.toggle('selected', index === sizeIndex);
      });
      
      updateModalTotal(itemId);
    }

    function toggleExtra(itemId, extraIndex) {
      const extras = window.currentCustomization.selectedExtras;
      const index = extras.indexOf(extraIndex);
      
      if (index > -1) {
        extras.splice(index, 1);
        document.querySelector(`[data-extra-index="${extraIndex}"]`).classList.remove('selected');
        document.getElementById(`extra-checkbox-${extraIndex}`).textContent = '';
      } else {
        extras.push(extraIndex);
        document.querySelector(`[data-extra-index="${extraIndex}"]`).classList.add('selected');
        document.getElementById(`extra-checkbox-${extraIndex}`).textContent = '✓';
      }
      
      updateModalTotal(itemId);
    }

    function updateModalTotal(itemId) {
      const restaurant = currentRestaurant;
      let item = null;
      
      if (restaurant.menuCategories) {
        for (const category of restaurant.menuCategories) {
          item = category.items.find(i => i.id === itemId);
          if (item) break;
        }
      } else if (restaurant.menu) {
        item = restaurant.menu.find(i => i.id === itemId);
      }

      if (!item) return;

      const selectedSize = window.currentCustomization.selectedSize;
      const selectedExtras = window.currentCustomization.selectedExtras;
      
      let total = item.price + item.sizes[selectedSize].priceModifier;
      
      selectedExtras.forEach(extraIndex => {
        total += item.extras[extraIndex].price;
      });
      
      document.getElementById('modal-total').textContent = `$${total.toLocaleString('es-CL')}`;
    }

    function addCustomizedItemToCart(restaurantId, itemId) {
      const restaurant = restaurants.find(r => r.id === restaurantId);
      let item = null;
      
      if (restaurant.menuCategories) {
        for (const category of restaurant.menuCategories) {
          item = category.items.find(i => i.id === itemId);
          if (item) break;
        }
      } else if (restaurant.menu) {
        item = restaurant.menu.find(i => i.id === itemId);
      }

      if (!item) return;

      const customization = window.currentCustomization;
      
      const selectedSize = item.sizes[customization.selectedSize];
      const selectedExtras = customization.selectedExtras.map(index => item.extras[index]);
      
      let totalPrice = item.price + selectedSize.priceModifier;
      selectedExtras.forEach(extra => {
        totalPrice += extra.price;
      });
      
      const detailsText = [
        selectedSize.name,
        ...selectedExtras.map(e => e.name)
      ].join(', ');
      
      cart.push({
        restaurantId: restaurant.id,
        restaurantName: restaurant.name,
        restaurantPhone: restaurant.phone,
        itemId: item.id,
        itemName: item.name,
        image: item.image,
        size: selectedSize.name,
        extras: selectedExtras.map(e => e.name),
        price: totalPrice,
        quantity: 1,
        details: detailsText
      });
      
      updateCartBadge();
      showToast('Agregado al carrito 🛒');
      closeCustomizationModal();
    }

    function selectDeliveryType(type) {
      deliveryType = type;
      renderCart();
    }

    function updateCartBadge() {
      const badge = document.getElementById('cart-count-badge');
      if (!badge) {
        setTimeout(updateCartBadge, 100);
        return;
      }
      
      const totalItems = cart.reduce((sum, item) => sum + item.quantity, 0);
      
      badge.textContent = totalItems;

      if (totalItems > 0) {
        badge.classList.add('visible');
      } else {
        badge.classList.remove('visible');
      }
    }

    function renderCart() {
      const cartContent = document.getElementById('cart-content');

      if (cart.length === 0) {
        cartContent.innerHTML = `
          <div class="cart-empty">
            <div class="cart-empty-icon">🛒</div>
            <p>Tu carrito está vacío</p>
            <button class="back-btn" onclick="showView('restaurants')" style="margin-top: 16px;">
              Ver Restaurantes
            </button>
          </div>
        `;
        return;
      }

      const subtotal = cart.reduce((sum, item) => sum + (item.price * item.quantity), 0);
      const deliveryFee = deliveryType === 'delivery' ? DELIVERY_FEE : 0;
      const total = subtotal + deliveryFee;

      cartContent.innerHTML = `
        <div class="delivery-options">
          <div class="delivery-option ${deliveryType === 'pickup' ? 'selected' : ''}" onclick="selectDeliveryType('pickup')">
            <div class="delivery-option-icon">🏃</div>
            <div class="delivery-option-title">Retiro</div>
            <div class="delivery-option-price">Gratis</div>
          </div>
          <div class="delivery-option ${deliveryType === 'delivery' ? 'selected' : ''}" onclick="selectDeliveryType('delivery')">
            <div class="delivery-option-icon">🚚</div>
            <div class="delivery-option-title">Delivery</div>
            <div class="delivery-option-price">+$${DELIVERY_FEE.toLocaleString('es-CL')}</div>
          </div>
        </div>

        <div class="cart-items">
          ${cart.map((item, index) => `
            <div class="cart-item">
              <div class="cart-item-image">${item.image}</div>
              <div class="cart-item-info">
                <h4 class="cart-item-name">${item.itemName}</h4>
                <p class="cart-item-restaurant">${item.restaurantName}</p>
                <p class="cart-item-details">${item.details}</p>
              </div>
              <div class="cart-item-actions">
                <div class="quantity-controls">
                  <button class="qty-btn" onclick="updateQuantity(${index}, -1)">−</button>
                  <span class="qty-display">${item.quantity}</span>
                  <button class="qty-btn" onclick="updateQuantity(${index}, 1)">+</button>
                </div>
                <span class="cart-item-price">$${(item.price * item.quantity).toLocaleString('es-CL')}</span>
                <button class="remove-btn" onclick="removeFromCart(${index})">��️</button>
              </div>
            </div>
          `).join('')}
        </div>
        
        <div class="cart-total">
          <div style="display: flex; justify-content: space-between; margin-bottom: 8px; font-size: 15px; color: #65676b;">
            <span>Subtotal:</span>
            <span>$${subtotal.toLocaleString('es-CL')}</span>
          </div>
          ${deliveryType === 'delivery' ? `
            <div style="display: flex; justify-content: space-between; margin-bottom: 8px; font-size: 15px; color: #65676b;">
              <span>Delivery:</span>
              <span>$${deliveryFee.toLocaleString('es-CL')}</span>
            </div>
          ` : ''}
          <div class="total-row" style="padding-top: 12px; border-top: 1px solid #e4e6eb;">
            <span>Total:</span>
            <span>$${total.toLocaleString('es-CL')}</span>
          </div>
        </div>

        <form class="customer-form" onsubmit="sendToWhatsApp(event)">
          <div class="form-group">
            <label class="form-label" for="customer-name">Tu Nombre</label>
            <input type="text" id="customer-name" class="form-input" placeholder="Ej: Juan Pérez" required>
          </div>
          <div class="form-group">
            <label class="form-label" for="customer-phone">Tu Teléfono</label>
            <input type="tel" id="customer-phone" class="form-input" placeholder="Ej: +56912345678" required>
          </div>
          ${deliveryType === 'delivery' ? `
            <div class="form-group">
              <label class="form-label" for="customer-address">Dirección de Entrega</label>
              <textarea id="customer-address" class="form-input textarea" placeholder="Ej: Av. Providencia 1234, Depto 501" required></textarea>
            </div>
          ` : ''}
          <button type="submit" class="whatsapp-btn">
            <span style="font-size: 24px;">📱</span>
            Enviar Pedido por WhatsApp
          </button>
        </form>
      `;
    }

    function updateQuantity(index, delta) {
      cart[index].quantity += delta;
      if (cart[index].quantity <= 0) {
        cart.splice(index, 1);
      }
      updateCartBadge();
      renderCart();
    }

    function removeFromCart(index) {
      cart.splice(index, 1);
      updateCartBadge();
      renderCart();
    }

    function clearCart() {
      if (cart.length === 0) return;
      
      const overlay = document.createElement('div');
      overlay.style.cssText = `
        position: fixed;
        top: 0;
        left: 0;
        right: 0;
        bottom: 0;
        background: rgba(0, 0, 0, 0.7);
        z-index: 2000;
        display: flex;
        align-items: center;
        justify-content: center;
        padding: 20px;
        animation: fadeIn 0.2s ease-in;
      `;
      
      overlay.innerHTML = `
        <div style="background: white; padding: 48px 40px; border-radius: 24px; box-shadow: 0 20px 60px rgba(0,0,0,0.4); max-width: 540px; width: 100%; animation: slideUp 0.3s cubic-bezier(0.34, 1.56, 0.64, 1); backdrop-filter: blur(10px);">
          <div style="text-align: center; margin-bottom: 40px;">
            <div style="font-size: 96px; margin-bottom: 24px; animation: pulse 2s ease-in-out infinite;">🗑️</div>
            <h3 style="margin: 0 0 16px 0; font-size: 36px; font-weight: 900; color: #050505; line-height: 1.2;">¿Vaciar el carrito?</h3>
            <p style="margin: 0; font-size: 20px; color: #65676b; line-height: 1.5;">Esta acción eliminará todos los productos de tu carrito</p>
          </div>
          <div style="display: flex; gap: 16px;">
            <button onclick="this.parentElement.parentElement.parentElement.remove()" style="flex: 1; background: #f0f2f5; color: #050505; border: none; padding: 18px 24px; border-radius: 14px; font-size: 20px; font-weight: 800; cursor: pointer; transition: all 0.3s; box-shadow: 0 2px 8px rgba(0,0,0,0.1);" onmouseover="this.style.background='#e4e6eb'; this.style.transform='translateY(-2px)'; this.style.boxShadow='0 4px 12px rgba(0,0,0,0.15)'" onmouseout="this.style.background='#f0f2f5'; this.style.transform='translateY(0)'; this.style.boxShadow='0 2px 8px rgba(0,0,0,0.1)'">Cancelar</button>
            <button onclick="confirmClearCart()" style="flex: 1; background: linear-gradient(135deg, #fa383e 0%, #dc3545 100%); color: white; border: none; padding: 18px 24px; border-radius: 14px; font-size: 20px; font-weight: 800; cursor: pointer; transition: all 0.3s; box-shadow: 0 4px 12px rgba(250,56,62,0.3);" onmouseover="this.style.background='linear-gradient(135deg, #dc3545 0%, #c82333 100%)'; this.style.transform='translateY(-2px)'; this.style.boxShadow='0 6px 20px rgba(250,56,62,0.4)'" onmouseout="this.style.background='linear-gradient(135deg, #fa383e 0%, #dc3545 100%)'; this.style.transform='translateY(0)'; this.style.boxShadow='0 4px 12px rgba(250,56,62,0.3)'">✓ Sí, vaciar</button>
          </div>
        </div>
      `;
      
      document.body.appendChild(overlay);
      
      overlay.addEventListener('click', function(e) {
        if (e.target === overlay) {
          overlay.remove();
        }
      });
    }

    function confirmClearCart() {
      cart = [];
      updateCartBadge();
      renderCart();
      document.querySelectorAll('body > div').forEach(div => {
        if (div.style.position === 'fixed' && div.style.bottom === '100px') {
          div.remove();
        }
      });
      showToast('Carrito vaciado ✓');
    }

    async function sendToWhatsApp(event) {
      event.preventDefault();

      const customerName = document.getElementById('customer-name').value;
      const customerPhone = document.getElementById('customer-phone').value;
      const customerAddress = deliveryType === 'delivery' ? document.getElementById('customer-address').value : '';
      const deliveryFee = deliveryType === 'delivery' ? DELIVERY_FEE : 0;

      const ordersByRestaurant = {};
      let hasClosedRestaurant = false;

      cart.forEach(item => {
        const restaurant = restaurants.find(r => r.id === item.restaurantId);
        const status = isRestaurantOpen(restaurant);

        if (!status.isOpen) {
          hasClosedRestaurant = true;
          showToast(`�� ${restaurant.name} está cerrado`);
          return;
        }

        if (!ordersByRestaurant[item.restaurantId]) {
          ordersByRestaurant[item.restaurantId] = {
            restaurantName: item.restaurantName,
            restaurantPhone: item.restaurantPhone,
            items: [],
            total: 0
          };
        }
        ordersByRestaurant[item.restaurantId].items.push(item);
        ordersByRestaurant[item.restaurantId].total += item.price * item.quantity;
      });

      if (hasClosedRestaurant) {
        return;
      }

      // Deshabilitar botón mientras se procesa
      const submitBtn = event.target.querySelector('button[type="submit"]');
      const originalButtonHTML = submitBtn.innerHTML;
      submitBtn.disabled = true;
      submitBtn.innerHTML = '<span style="font-size: 24px;">⏳</span> Guardando pedido...';

      try {
        // Guardar cada pedido en localStorage
        for (const [restaurantId, order] of Object.entries(ordersByRestaurant)) {
          const orderTotal = order.total + deliveryFee;
          
          const orderData = {
            id: Date.now().toString() + Math.random().toString(36).substr(2, 9),
            restaurant_id: restaurantId,
            restaurant_name: order.restaurantName,
            items: order.items.map(i => `${i.itemName} (${i.details}) x${i.quantity}`).join(', '),
            subtotal: order.total,
            delivery_fee: deliveryFee,
            total: orderTotal,
            delivery_type: deliveryType,
            customer_name: customerName,
            customer_phone: customerPhone,
            customer_address: customerAddress || 'Retiro en local',
            status: "Enviado",
            created_at: new Date().toISOString()
          };

          orders.unshift(orderData);
        }
        
        // Guardar en localStorage
        localStorage.setItem('orders', JSON.stringify(orders));

        // Ahora abrir WhatsApp DESPUÉS de guardar exitosamente
        submitBtn.innerHTML = '<span style="font-size: 24px;">📱</span> Abriendo WhatsApp...';
        
        for (const [restaurantId, order] of Object.entries(ordersByRestaurant)) {
          const orderTotal = order.total + deliveryFee;
          
          let message = `¡Hola! Soy ${customerName}\n\n` +
            `📱 Mi teléfono: ${customerPhone}\n\n` +
            `${deliveryType === 'delivery' ? '🚚 *DELIVERY*' : '🏃 *RETIRO EN LOCAL*'}\n`;
          
          if (deliveryType === 'delivery') {
            message += `📍 Dirección: ${customerAddress}\n`;
          }
          
          message += `\n🛒 *Mi Pedido:*\n` +
            order.items.map(item => 
              `• ${item.itemName} (${item.details}) x${item.quantity} - $${(item.price * item.quantity).toLocaleString('es-CL')}`
            ).join('\n') +
            `\n\n💵 Subtotal: $${order.total.toLocaleString('es-CL')}`;
          
          if (deliveryType === 'delivery') {
            message += `\n🚚 Delivery: $${deliveryFee.toLocaleString('es-CL')}`;
          }
          
          message += `\n\n💰 *Total: $${orderTotal.toLocaleString('es-CL')}*\n\n¡Gracias!`;

          const whatsappUrl = `https://wa.me/${order.restaurantPhone}?text=${encodeURIComponent(message)}`;
          window.open(whatsappUrl, '_blank', 'noopener,noreferrer');
        }

        // Limpiar carrito y mostrar éxito
        cart = [];
        updateCartBadge();
        showToast('✅ ¡Pedido guardado y enviado!');
        showView('orders');
      } catch (error) {
        console.error('Error completo:', error);
        showToast('�� Error al procesar pedido');
        submitBtn.disabled = false;
        submitBtn.innerHTML = originalButtonHTML;
      }
    }

    function renderOrders() {
      const ordersList = document.getElementById('orders-list');

      if (orders.length === 0) {
        ordersList.innerHTML = `
          <div class="cart-empty">
            <div class="cart-empty-icon">📋</div>
            <p>No tienes pedidos a��n</p>
            <button class="back-btn" onclick="showView('restaurants')" style="margin-top: 16px;">
              Hacer un Pedido
            </button>
          </div>
        `;
        return;
      }

      ordersList.innerHTML = orders.map(order => `
        <div class="order-card">
          <div class="order-header">
            <div>
              <h3 class="order-restaurant">${order.restaurant_name}</h3>
              <p class="order-date">${new Date(order.created_at).toLocaleString('es')}</p>
              <p style="font-size: 13px; color: #65676b; margin: 4px 0 0 0;">
                ${order.delivery_type === 'delivery' ? '🚚 Delivery' : '🏃 Retiro en local'}
              </p>
            </div>
            <span class="order-status">${order.status}</span>
          </div>
          <div class="order-items">${order.items}</div>
          <div class="order-footer">
            <span class="order-total">$${order.total.toLocaleString('es-CL')}</span>
            <span style="font-size: 13px; color: #718096;">
              Cliente: ${order.customer_name}
            </span>
          </div>
        </div>
      `).join('');
    }

    function showView(viewName) {
      document.querySelectorAll('.view').forEach(view => view.classList.remove('active'));
      document.querySelectorAll('.nav-tab').forEach(tab => tab.classList.remove('active'));

      if (viewName === 'restaurants') {
        if (window.location.hash) {
          history.pushState('', document.title, window.location.pathname + window.location.search);
        }
        document.getElementById('restaurants-view').classList.add('active');
        document.querySelector('[data-view="restaurants"]').classList.add('active');
      } else if (viewName === 'profile') {
        document.getElementById('profile-view').classList.add('active');
      } else if (viewName === 'cart') {
        document.getElementById('cart-view').classList.add('active');
        document.querySelector('[data-view="cart"]').classList.add('active');
        renderCart();
      } else if (viewName === 'orders') {
        document.getElementById('orders-view').classList.add('active');
        document.querySelector('[data-view="orders"]').classList.add('active');
        renderOrders();
      }
    }

    function setupNavigation() {
      document.querySelectorAll('.nav-tab').forEach(tab => {
        tab.addEventListener('click', () => {
          const view = tab.getAttribute('data-view');
          showView(view);
        });
      });
    }

    function shareRestaurant() {
      if (!currentRestaurant) return;

      const baseUrl = window.location.origin + window.location.pathname;
      const shareUrl = `${baseUrl}#${currentRestaurant.url}`;
      const shareText = `¡Mira el menú de ${currentRestaurant.name}! ${currentRestaurant.description}`;

      const tempInput = document.createElement('input');
      tempInput.value = shareUrl;
      document.body.appendChild(tempInput);
      tempInput.select();
      tempInput.setSelectionRange(0, 99999);
      
      try {
        document.execCommand('copy');
        showToast('¡Enlace copiado! ✓');
      } catch (err) {
        showToast('Error al copiar enlace');
      }
      
      document.body.removeChild(tempInput);

      if (navigator.share) {
        navigator.share({
          title: currentRestaurant.name,
          text: shareText,
          url: shareUrl
        }).catch(() => {});
      }
    }

    function showToast(message) {
      const toast = document.createElement('div');
      toast.textContent = message;
      toast.style.cssText = `
        position: fixed;
        bottom: 100px;
        right: 24px;
        background: #2d3748;
        color: white;
        padding: 12px 20px;
        border-radius: 8px;
        box-shadow: 0 4px 12px rgba(0,0,0,0.2);
        z-index: 1000;
        font-size: 14px;
        font-weight: 600;
      `;
      document.body.appendChild(toast);
      setTimeout(() => toast.remove(), 2000);
    }



    async function onConfigChange(config) {
      // No hay elementos de configuración visibles ahora
    }

    function mapToCapabilities(config) {
      return {
        recolorables: [],
        borderables: [],
        fontEditable: undefined,
        fontSizeable: undefined
      };
    }

    function mapToEditPanelValues(config) {
      return new Map([
        ["app_title", config.app_title || defaultConfig.app_title],
        ["welcome_message", config.welcome_message || defaultConfig.welcome_message]
      ]);
    }

    async function initApp() {
      // Evitar inicialización duplicada
      if (sdkInitialized) {
        return;
      }
      sdkInitialized = true;

      if (window.elementSdk) {
        window.elementSdk.init({
          defaultConfig,
          onConfigChange,
          mapToCapabilities,
          mapToEditPanelValues
        });
      }

      init();
    }

    if (document.readyState === 'loading') {
      document.addEventListener('DOMContentLoaded', initApp);
    } else {
      initApp();
    }
  </script>
 <script>(function(){function c(){var b=a.contentDocument||a.contentWindow.document;if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'9a76a4fbb2a788ab',t:'MTc2NDYzNDY3OS4wMDAwMDA='};var a=document.createElement('script');a.nonce='';a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script></body>
</html>
