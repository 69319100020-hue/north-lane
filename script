document.addEventListener('DOMContentLoaded', () => {
  // Elements
  const mobileMenuBtn = document.getElementById('mobileMenuBtn');
  const navbar = document.getElementById('navbar');
  const navLinks = document.querySelectorAll('.nav-link');

  const cartBtn = document.getElementById('cartBtn');
  const closeCartBtn = document.getElementById('closeCartBtn');
  const cartOverlay = document.getElementById('cartOverlay');
  const cartDrawer = document.getElementById('cartDrawer');
  const cartCountEl = document.getElementById('cartCount');
  const cartItemsContainer = document.getElementById('cartItemsContainer');
  const subtotalPriceEl = document.getElementById('subtotalPrice');
  const discountPriceEl = document.getElementById('discountPrice');
  const totalPriceEl = document.getElementById('totalPrice');
  const promoStatusText = document.getElementById('promoStatusText');
  const checkoutBtn = document.getElementById('checkoutBtn');

  const addToCartBtns = document.querySelectorAll('.add-to-cart-btn');
  const copyPromoBtn = document.getElementById('copyPromoBtn');
  const promoCodeEl = document.getElementById('promoCode');
  const toastEl = document.getElementById('toast');

  // Cart State
  let cart = [];
  let toastTimer;

  // Show Toast Message
  function showToast(message) {
    toastEl.textContent = message;
    toastEl.classList.add('show');
    clearTimeout(toastTimer);
    toastTimer = setTimeout(() => {
      toastEl.classList.remove('show');
    }, 2600);
  }

  // Mobile Menu Toggle
  mobileMenuBtn.addEventListener('click', () => {
    const isOpen = navbar.classList.toggle('open');
    mobileMenuBtn.setAttribute('aria-expanded', isOpen);
  });

  // Close mobile menu when clicking a link & update active state
  navLinks.forEach((link) => {
    link.addEventListener('click', () => {
      navbar.classList.remove('open');
      mobileMenuBtn.setAttribute('aria-expanded', 'false');
      navLinks.forEach((item) => item.classList.remove('active'));
      link.classList.add('active');
    });
  });

  // Open & Close Cart Drawer
  function openCart() {
    cartDrawer.classList.add('open');
    cartOverlay.classList.add('open');
    cartDrawer.setAttribute('aria-hidden', 'false');
  }

  function closeCart() {
    cartDrawer.classList.remove('open');
    cartOverlay.classList.remove('open');
    cartDrawer.setAttribute('aria-hidden', 'true');
  }

  cartBtn.addEventListener('click', openCart);
  closeCartBtn.addEventListener('click', closeCart);
  cartOverlay.addEventListener('click', closeCart);

  // Add Product to Cart
  addToCartBtns.forEach((btn) => {
    btn.addEventListener('click', () => {
      const name = btn.dataset.name;
      const price = Number(btn.dataset.price);

      const existingItem = cart.find((item) => item.name === name);
      if (existingItem) {
        existingItem.qty += 1;
      } else {
        cart.push({ name, price, qty: 1 });
      }

      renderCart();
      showToast(`เพิ่ม "${name}" ลงตะกร้าแล้ว`);
    });
  });

  // Update Item Quantity
  window.updateQty = function (index, change) {
    cart[index].qty += change;
    if (cart[index].qty <= 0) {
      cart.splice(index, 1);
    }
    renderCart();
  };

  // Render Cart & Calculate 10% Promotion (Buy 2+ items)
  function renderCart() {
    const totalQty = cart.reduce((sum, item) => sum + item.qty, 0);
    const subtotal = cart.reduce((sum, item) => sum + item.price * item.qty, 0);

    // โปรโมชั่น: ซื้อสินค้า 2 ชิ้นขึ้นไป รับส่วนลด 10%
    const isEligible = totalQty >= 2;
    const discount = isEligible ? Math.round(subtotal * 0.1) : 0;
    const total = subtotal - discount;

    cartCountEl.textContent = totalQty;
    subtotalPriceEl.textContent = `${subtotal.toLocaleString()} บาท`;
    discountPriceEl.textContent = `-${discount.toLocaleString()} บาท`;
    totalPriceEl.textContent = `${total.toLocaleString()} บาท`;

    if (isEligible) {
      promoStatusText.textContent = 'ยินดีด้วย! คุณได้รับส่วนลด 10% (ซื้อครบ 2 ชิ้น)';
      promoStatusText.classList.add('active-promo');
    } else {
      const needMore = 2 - totalQty;
      promoStatusText.textContent = `เลือกเพิ่มอีก ${needMore} ชิ้น เพื่อรับส่วนลด 10%`;
      promoStatusText.classList.remove('active-promo');
    }

    if (cart.length === 0) {
      cartItemsContainer.innerHTML = '<p class="empty-cart-msg">ยังไม่มีสินค้าในตะกร้า</p>';
      return;
    }

    cartItemsContainer.innerHTML = cart
      .map(
        (item, index) => `
        <div class="cart-item">
          <div>
            <div class="cart-item-title">${item.name}</div>
            <div class="cart-item-price">${item.price.toLocaleString()} บาท / ตัว</div>
          </div>
          <div class="qty-controls">
            <button class="qty-btn" onclick="updateQty(${index}, -1)" aria-label="ลดจำนวน">-</button>
            <span>${item.qty}</span>
            <button class="qty-btn" onclick="updateQty(${index}, 1)" aria-label="เพิ่มจำนวน">+</button>
          </div>
        </div>
      `
      )
      .join('');
  }

  // Copy Promo Code
  copyPromoBtn.addEventListener('click', () => {
    const code = promoCodeEl.textContent.trim();
    if (navigator.clipboard) {
      navigator.clipboard.writeText(code);
    }
    showToast(`คัดลอกโค้ด ${code} เรียบร้อยแล้ว`);
  });

  // Checkout Action
  checkoutBtn.addEventListener('click', () => {
    if (cart.length === 0) {
      showToast('กรุณาเลือกสินค้าลงตะกร้าก่อนสั่งซื้อ');
      return;
    }
    const totalText = totalPriceEl.textContent;
    alert(`ขอบคุณที่สั่งซื้อสินค้ากับ NORTH LANE\nยอดชำระสุทธิ: ${totalText}\nทีมงานจะติดต่อกลับเพื่อยืนยันออเดอร์ทันที`);
    cart = [];
    renderCart();
    closeCart();
  });

  // Highlight active nav link on scroll
  const sections = document.querySelectorAll('section[id], footer[id]');
  window.addEventListener('scroll', () => {
    const scrollPos = window.scrollY + 120;
    sections.forEach((sec) => {
      if (scrollPos >= sec.offsetTop && scrollPos < sec.offsetTop + sec.offsetHeight) {
        const id = sec.getAttribute('id');
        navLinks.forEach((link) => {
          link.classList.toggle('active', link.getAttribute('href') === `#${id}`);
        });
      }
    });
  });
});