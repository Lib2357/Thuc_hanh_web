# 23810310276-PhamNguyenHung-BagistoHeadless

## Thong tin sinh vien

- Ho ten: Pham Nguyen Hung
- MSSV: 23810310276
- Repo GitHub: `https://github.com/Lib2357/Thuc_hanh_web.git`

## Muc tieu

- Nam vung kien truc Headless Commerce giua Front-end va Back-end.
- Truy van du lieu bang GraphQL tren Bagisto.
- Xay dung frontend don gian hien thi du lieu thuc te tu API.

## Anh minh chung

### 1. Danh sach 03 san pham trong Admin

![Admin Products](screenshots/admin-products.png)

### 2. Query 3 kem Console log

![Query 3 Console](screenshots/query3-console.png)

### 3. Giao dien frontend

![Frontend Demo](screenshots/client.png)

![Video quay màn hình](screenshots/video.mp4)

## GraphQL Queries

### Query 1: Lay danh sach Categories

```graphql
query Categories {
  homeCategories(getCategoryTree: true) {
    id
    name
    slug
  }
}
```

### Query 2: Lay 05 san pham moi nhat

```graphql
query LatestProducts {
  allProducts(
    input: [
      { key: "page", value: "1" }
      { key: "limit", value: "5" }
      { key: "sort", value: "created_at" }
      { key: "order", value: "desc" }
    ]
  ) {
    data {
      id
      name
      price
      description
      urlKey
    }
  }
}
```

### Query 3: Loc 03 san pham co ten chua ho ten sinh vien

```graphql
query ProductsByStudentName {
  allProducts(
    input: [
      { key: "page", value: "1" }
      { key: "limit", value: "3" }
      { key: "name", value: "PhamNguyenHung" }
      { key: "sort", value: "created_at" }
      { key: "order", value: "desc" }
    ]
  ) {
    data {
      id
      name
      price
      description
      urlKey
    }
  }
}
```

Console minh chung:

```js
console.log("Bai lam cua: Pham Nguyen Hung")
```

## Frontend

- File giao dien: [public/student-headless-demo.html](/d:/Application/xampp/htdocs/THWEB/public/student-headless-demo.html)
- Header hien thi ho ten va MSSV.
- Body hien thi danh sach san pham dang card.
- Moi card gom ten san pham, gia va nut `Chi tiet`.
- Ma nguon co comment giai thich doan goi GraphQL API bang Fetch API.

## Tra loi cau hoi bat buoc

### 1. So sanh payload giua REST API va GraphQL

Trong bai lam nay, neu dung REST API de lay toan bo thong tin san pham thi payload thuong lon hon vi server tra ve nhieu truong ma giao dien khong can su dung. Voi GraphQL, em chi lay cac truong can thiet nhu `id`, `name`, `price`, `description`, `urlKey`, nen du lieu gon hon, giam bang thong va giup frontend hien thi nhanh hon.

### 2. Neu muon thay doi gia san pham qua Headless API, dung Query hay Mutation?

Em se dung `Mutation` vi day la thao tac thay doi du lieu. `Query` chi dung de doc du lieu, con `Mutation` dung cho cac hanh dong them, sua, xoa. Viec cap nhat gia san pham la hanh dong sua du lieu trong he thong nen phai dung `Mutation`.
