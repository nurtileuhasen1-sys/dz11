import java.time.LocalDateTime;
import java.util.ArrayList;
import java.util.List;
import java.util.Random;

abstract class User {
    protected int id;
    protected String name;
    protected String email;
    protected String address = "Адрес не указан";
    protected String phone = "Телефон не указан";
    protected final String role;

    public User(String name, String email, String role) {
        this.id = new Random().nextInt(100000) + 1;
        this.name = name;
        this.email = email;
        this.role = role;
    }

    public void register() {}
    
    public void login() {}
    
    public void updateData(String newAddress, String newPhone) {
        this.address = newAddress;
        this.phone = newPhone;
    }

    public String getAddress() { return address; }
    public String getName() { return name; }
}

class Client extends User {
    private int loyaltyPoints = 0;
    private final List<Order> orderHistory = new ArrayList<>();

    public Client(String name, String email) {
        super(name, email, "CLIENT");
    }

    public void addLoyaltyPoints(int points) {
        loyaltyPoints += points;
        System.out.println("Клиенту " + name + " начислено " + points + " баллов лояльности. Всего: " + loyaltyPoints);
    }
    
    public void addOrderToHistory(Order order) {
        orderHistory.add(order);
    }

    public int getLoyaltyPoints() { return loyaltyPoints; }
}

class Admin extends User {
    public Admin(String name, String email) {
        super(name, email, "ADMIN");
    }

    public void logAction(String action) {
        String timestamp = LocalDateTime.now().toString();
        System.out.println("[ADMIN LOG] (" + timestamp + ") " + action);
    }
}

class Product {
    private final int id;
    private String name;
    private String description;
    private double price;
    private int stock;
    private Category category;
    private double discountPercentage;

    public Product(int id, String name, String description, double price, int stock, Category category, double discount) {
        this.id = id;
        this.name = name;
        this.description = description;
        this.price = price;
        this.stock = stock;
        this.category = category;
        this.discountPercentage = discount;
    }

    public double getFinalPrice() {
        return price * (1.0 - discountPercentage);
    }
    
    public void update(String name, double price, int stock) {
        this.name = name;
        this.price = price;
        this.stock = stock;
    }
    
    public int getId() { return id; }
    public String getName() { return name; }
    public double getPrice() { return price; }
}

class Category {
    private final int id;
    private final String name;

    public Category(int id, String name) {
        this.id = id;
        this.name = name;
    }
}

class Order {
    private final int id;
    private final Client client;
    private final LocalDateTime creationDate;
    private double total = 0;
    private PromoCode appliedPromoCode;
    private final List<OrderItem> items = new ArrayList<>();

    enum Status { CREATED, PROCESSING, DELIVERING, COMPLETED, CANCELED }
    private Status status = Status.CREATED;

    public Order(int id, Client client) {
        this.id = id;
        this.client = client;
        this.creationDate = LocalDateTime.now();
    }

    public void addProduct(Product p, int quantity) {
        items.add(new OrderItem(p, quantity, p.getFinalPrice())); 
    }

    public void applyPromo(PromoCode code) {
        if (code.isApplicable()) {
            this.appliedPromoCode = code;
            System.out.println("Промокод " + code.getCode() + " применен к заказу #" + id);
        } else {
            System.out.println("Промокод " + code.getCode() + " недействителен.");
        }
    }

    public void calculateTotal() {
        double subtotal = items.stream()
            .mapToDouble(item -> item.getPriceOnOrder() * item.getQuantity())
            .sum();
        
        if (appliedPromoCode != null) {
            subtotal = subtotal * (1.0 - appliedPromoCode.getDiscountValue());
        }
        
        this.total = subtotal;
    }

    public void cancel() { 
        status = Status.CANCELED; 
        System.out.println("Заказ #" + id + " отменен.");
    }

    public void pay() { 
        status = Status.PROCESSING; 
        System.out.println("Заказ #" + id + " переведен в статус: " + status);
    }

    public int getId() { return id; }
    public double getTotal() { return total; }
    public Client getClient() { return client; }
}

class OrderItem {
    private final Product product;
    private final int quantity;
    private final double priceOnOrder;

    public OrderItem(Product p, int q, double priceOnOrder) {
        this.product = p;
        this.quantity = q;
        this.priceOnOrder = priceOnOrder;
    }

    public Product getProduct() { return product; }
    public int getQuantity() { return quantity; }
    public double getPriceOnOrder() { return priceOnOrder; }
}

class PromoCode {
    private final String code;
    private final double discountValue;
    private boolean active = true;

    public PromoCode(String code, double discountValue) {
        this.code = code;
        this.discountValue = discountValue;
    }

    public boolean isApplicable() {
        return active && discountValue > 0;
    }
    
    public String getCode() { return code; }
    public double getDiscountValue() { return discountValue; }
}

interface IPayable {
    void process();
    void refund();
}

abstract class PaymentMethod implements IPayable {
    protected double amount;
    protected String status = "NEW";

    public PaymentMethod(double amount) {
        this.amount = amount;
    }
}

class CardPayment extends PaymentMethod {
    public CardPayment(double amount) { super(amount); }

    @Override
    public void process() {
        status = "PAID";
        System.out.println("==> Оплата картой на сумму " + String.format("%.2f", amount) + " тг. Успешно.");
    }

    @Override
    public void refund() {
        status = "REFUNDED";
        System.out.println("==> Осуществлен возврат на карту.");
    }
}

class WalletPayment extends PaymentMethod {
    public WalletPayment(double amount) { super(amount); }

    @Override
    public void process() {
        status = "PAID";
        System.out.println("==> Оплата электронным кошельком на сумму " + String.format("%.2f", amount) + " тг. Успешно.");
    }

    @Override
    public void refund() {
        status = "REFUNDED";
        System.out.println("==> Осуществлен возврат на электронный кошелек.");
    }
}

class Delivery {
    private final int id;
    private final String address;
    private final Courier courier;
    private String status = "WAITING";

    public Delivery(int id, String address, Courier courier) {
        this.id = id;
        this.address = address;
        this.courier = courier;
    }

    public void send() {
        status = "ON_THE_WAY";
        System.out.println("Заказ отправлен. Курьер: " + courier.getName() + ", статус: " + status);
    }

    public void complete() {
        status = "DELIVERED";
        System.out.println("Заказ доставлен по адресу " + address + ". Статус: " + status);
    }
}

class Courier {
    private final String name;

    public Courier(String name) {
        this.name = name;
    }

    public String getName() { return name; }
}

class Review {
    private final Client client;
    private final Product product;
    private final int rating;
    private final String comment;
    private final LocalDateTime date;

    public Review(Client client, Product product, int rating, String comment) {
        this.client = client;
        this.product = product;
        this.rating = rating;
        this.comment = comment;
        this.date = LocalDateTime.now();
        
        System.out.println("Отзыв оставлен: " + client.getName() + " оценил " + product.getName() + " на " + rating + "/5.");
    }
}

public class ECommerceSystem {
    public static void main(String[] args) {
        Client client = new Client("Алихан", "alikhan@example.com");
        client.updateData("ул. Сатпаева 12", "+77011234567");
        Admin admin = new Admin("Администратор Магазина", "admin@store.com");

        Category electronics = new Category(1, "Электроника");
        Category periphery = new Category(2, "Периферия");
        
        Product p1 = new Product(1, "Ноутбук ASUS", "Игровой", 350000, 5, electronics, 0.10);
        Product p2 = new Product(2, "Мышка Razer", "Игровая", 15000, 20, periphery, 0.00);

        Order order = new Order(1001, client);
        order.addProduct(p1, 1);
        order.addProduct(p2, 2);

        PromoCode promo = new PromoCode("SALE10", 0.10);
        order.applyPromo(promo);
        
        admin.logAction("Пользователь " + client.getName() + " создал заказ #" + order.getId());
        
        order.calculateTotal();

        System.out.println("\n--- Детали Заказа ---");
        System.out.println("Итого к оплате (с учетом промокода): " + String.format("%.2f", order.getTotal()) + " тг.");
        System.out.println("---------------------\n");

        IPayable payment = new CardPayment(order.getTotal()); 
        payment.process();
        order.pay();

        Courier courier = new Courier("Бауыржан");
        Delivery delivery = new Delivery(1, client.getAddress(), courier);
        delivery.send();
        
        Review r = new Review(client, p1, 5, "Супер товар! Доставили быстро.");
        client.addLoyaltyPoints(50);
        
        delivery.complete();
        client.addOrderToHistory(order);

        System.out.println("\n=== Система электронной коммерции: Запуск завершен ===");
    }
}
