{% extends 'store/base.html' %}
{% block title %}My Orders - ShopEase{% endblock %}
{% block extra_css %}
<style>
    .orders-container { max-width: 900px; margin: 40px auto; padding: 0 20px; }
    .order-card { background: white; border-radius: 12px; padding: 25px; margin-bottom: 20px; box-shadow: 0 2px 15px rgba(0,0,0,0.08); display: grid; grid-template-columns: 1fr auto; align-items: center; gap: 20px; }
    .order-id { font-weight: 700; font-size: 1.1rem; color: #1a1a2e; margin-bottom: 5px; }
    .order-date { color: #888; font-size: 0.85rem; margin-bottom: 8px; }
    .order-total { font-size: 1.2rem; font-weight: 700; color: #e94560; }
    .status-badge { display: inline-block; padding: 5px 14px; border-radius: 20px; font-size: 0.82rem; font-weight: 600; margin-bottom: 10px; }
    .status-pending { background: #fff3cd; color: #856404; }
    .status-processing { background: #cce5ff; color: #004085; }
    .status-shipped { background: #d4edda; color: #155724; }
    .status-delivered { background: #d4edda; color: #155724; }
    .status-cancelled { background: #f8d7da; color: #721c24; }
    .btn-view-order { background: #1a1a2e; color: white; padding: 10px 22px; border-radius: 8px; text-decoration: none; font-size: 0.9rem; transition: background 0.2s; }
    .btn-view-order:hover { background: #e94560; }
    .empty-orders { text-align: center; padding: 80px 20px; color: #888; }
    .empty-orders i { font-size: 4rem; color: #ddd; margin-bottom: 20px; }
</style>
{% endblock %}
{% block content %}
<div class="orders-container">
    <h1 style="color:#1a1a2e;margin-bottom:30px;"><i class="fas fa-box"></i> My Orders</h1>
    {% for order in orders %}
    <div class="order-card">
        <div>
            <div class="order-id">Order #{{ order.id }}</div>
            <div class="order-date"><i class="fas fa-calendar"></i> {{ order.created_at|date:"d M Y, H:i" }}</div>
            <span class="status-badge status-{{ order.status }}">{{ order.get_status_display }}</span>
            <div style="font-size:0.88rem;color:#666;">{{ order.items.count }} item(s)</div>
        </div>
        <div style="text-align:right;">
            <div class="order-total">₹{{ order.total_price }}</div>
            <a href="/orders/{{ order.id }}/" class="btn-view-order" style="display:inline-block;margin-top:10px;">View Details</a>
        </div>
    </div>
    {% empty %}
    <div class="empty-orders">
        <i class="fas fa-box-open"></i>
        <h2>No orders yet</h2>
        <p style="margin-bottom:20px;">Start shopping to see your orders here!</p>
        <a href="/products/" style="background:#e94560;color:white;padding:12px 28px;border-radius:8px;text-decoration:none;">Shop Now</a>
    </div>
    {% endfor %}
</div>
{% endblock %}
