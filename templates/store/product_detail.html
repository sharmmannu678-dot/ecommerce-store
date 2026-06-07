{% extends 'store/base.html' %}
{% block title %}{{ product.name }} - ShopEase{% endblock %}
{% block extra_css %}
<style>
    .detail-container { max-width: 1000px; margin: 40px auto; padding: 0 20px; }
    .detail-card { background: white; border-radius: 16px; overflow: hidden; box-shadow: 0 4px 20px rgba(0,0,0,0.1); display: grid; grid-template-columns: 1fr 1fr; }
    .detail-img { background: linear-gradient(135deg, #1a1a2e, #0f3460); display: flex; align-items: center; justify-content: center; min-height: 350px; }
    .detail-img i { font-size: 8rem; color: rgba(255,255,255,0.2); }
    .detail-info { padding: 40px; }
    .detail-category { color: #e94560; font-size: 0.85rem; font-weight: 600; text-transform: uppercase; letter-spacing: 1px; margin-bottom: 10px; }
    .detail-name { font-size: 1.8rem; font-weight: 700; color: #1a1a2e; margin-bottom: 15px; }
    .detail-price { font-size: 2rem; font-weight: 800; color: #e94560; margin-bottom: 20px; }
    .detail-desc { color: #666; line-height: 1.7; margin-bottom: 25px; }
    .stock-badge { display: inline-block; padding: 5px 14px; border-radius: 20px; font-size: 0.85rem; font-weight: 600; margin-bottom: 25px; }
    .in-stock { background: #d4edda; color: #155724; }
    .out-stock { background: #f8d7da; color: #721c24; }
    .btn-add { background: #e94560; color: white; border: none; padding: 14px 35px; border-radius: 8px; font-size: 1rem; cursor: pointer; width: 100%; font-weight: 600; transition: background 0.2s; text-decoration: none; display: block; text-align: center; }
    .btn-add:hover { background: #c73652; }
    .related-section { margin-top: 50px; }
    .related-section h2 { font-size: 1.4rem; margin-bottom: 20px; color: #1a1a2e; }
    .related-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(200px, 1fr)); gap: 20px; }
    .related-card { background: white; border-radius: 10px; overflow: hidden; box-shadow: 0 2px 10px rgba(0,0,0,0.08); }
    .related-img { height: 140px; background: linear-gradient(135deg, #764ba2, #667eea); display: flex; align-items: center; justify-content: center; }
    .related-img i { font-size: 2.5rem; color: rgba(255,255,255,0.4); }
    .related-info { padding: 12px; }
    .related-name { font-size: 0.9rem; font-weight: 600; margin-bottom: 5px; }
    .related-price { color: #e94560; font-weight: 700; margin-bottom: 8px; }
    .related-link { display: block; text-align: center; background: #f0f0f0; color: #333; padding: 7px; border-radius: 5px; text-decoration: none; font-size: 0.82rem; }
    .related-link:hover { background: #1a1a2e; color: white; }
</style>
{% endblock %}
{% block content %}
<div class="detail-container">
    <div class="detail-card">
        <div class="detail-img">
            {% if product.image %}
            <img src="{{ product.image.url }}" alt="{{ product.name }}" style="width:100%;height:100%;object-fit:cover;">
            {% else %}
            <i class="fas fa-box"></i>
            {% endif %}
        </div>
        <div class="detail-info">
            <div class="detail-category">{{ product.category.name }}</div>
            <div class="detail-name">{{ product.name }}</div>
            <div class="detail-price">₹{{ product.price }}</div>
            <div class="stock-badge {% if product.stock > 0 %}in-stock{% else %}out-stock{% endif %}">
                {% if product.stock > 0 %}<i class="fas fa-check-circle"></i> In Stock ({{ product.stock }} left){% else %}<i class="fas fa-times-circle"></i> Out of Stock{% endif %}
            </div>
            <p class="detail-desc">{{ product.description }}</p>
            {% if user.is_authenticated %}
                {% if product.stock > 0 %}
                <a href="/cart/add/{{ product.id }}/" class="btn-add"><i class="fas fa-cart-plus"></i> Add to Cart</a>
                {% else %}
                <button class="btn-add" style="background:#ccc;cursor:not-allowed;">Out of Stock</button>
                {% endif %}
            {% else %}
            <a href="/login/" class="btn-add"><i class="fas fa-sign-in-alt"></i> Login to Buy</a>
            {% endif %}
        </div>
    </div>

    {% if related %}
    <div class="related-section">
        <h2>Related Products</h2>
        <div class="related-grid">
            {% for p in related %}
            <div class="related-card">
                <div class="related-img"><i class="fas fa-box"></i></div>
                <div class="related-info">
                    <div class="related-name">{{ p.name }}</div>
                    <div class="related-price">₹{{ p.price }}</div>
                    <a href="/product/{{ p.slug }}/" class="related-link">View Details</a>
                </div>
            </div>
            {% endfor %}
        </div>
    </div>
    {% endif %}
</div>
{% endblock %}
