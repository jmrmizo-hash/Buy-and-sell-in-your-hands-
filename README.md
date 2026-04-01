<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <title>لوحة تحكم المتجر</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/bootstrap.min.css" rel="stylesheet">
    <style>
        body { background-color: #f8f9fa; }
        .sidebar { height: 100vh; background: #343a40; color: white; padding: 30px; }
        .main-content { padding: 30px; }
    </style>
</head>
<body>

<div class="container-fluid">
    <div class="row">
        <nav class="col-md-2 sidebar">
            <h3>HAMZA MARKET</h3>
            <hr>
            <ul class="nav flex-column">
                <li class="nav-item"><a class="nav-link text-white" href="#">الرئيسية</a></li>
                <li class="nav-item"><a class="nav-link text-white" href="#">المنتجات</a></li>
                <li class="nav-item"><a class="nav-link text-white" href="#">الطلبات</a></li>
            </ul>
        </nav>

        <main class="col-md-10 main-content">
            <div class="d-flex justify-content-between mb-4">
                <h2>إدارة المنتجات</h2>
                <button class="btn btn-primary" onclick="addProduct()">إضافة منتج جديد +</button>
            </div>

            <table class="table table-hover bg-white shadow-sm">
                <thead class="table-dark">
                    <tr>
                        <th>ID</th>
                        <th>اسم المنتج</th>
                        <th>السعر</th>
                        <th>الحالة</th>
                        <th>إجراءات</th>
                    </tr>
                </thead>
                <tbody id="productTable">
                    </tbody>
            </table>
        </main>
    </div>
</div>

<script>
    // بيانات تجريبية
    const products = [
        { id: 1, name: "هاتف ذكي", price: "500$", status: "متوفر" },
        { id: 2, name: "ساعة ذكية", price: "150$", status: "نفذت" }
    ];

    function renderProducts() {
        const table = document.getElementById('productTable');
        table.innerHTML = products.map(p => `
            <tr>
                <td>${p.id}</td>
                <td>${p.name}</td>
                <td>${p.price}</td>
                <td><span class="badge ${p.status === 'متوفر' ? 'bg-success' : 'bg-danger'}">${p.status}</span></td>
                <td>
                    <button class="btn btn-sm btn-info">تعديل</button>
                    <button class="btn btn-sm btn-danger">حذف</button>
                </td>
            </tr>
        `).join('');
    }
    renderProducts();
</script>
</body>
</html>
