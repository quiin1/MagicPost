# Magic Post

Giao diện web (front-end) cho dịch vụ chuyển phát / bưu chính **Magic Post**: landing page giới thiệu dịch vụ, tra cứu vận đơn, ước tính cước phí, tìm bưu cục, đăng nhập/đăng ký và khung các trang quản lý theo vai trò.

> Hiện tại dự án chỉ có phần giao diện, **chưa có backend**: dữ liệu (thành phố, quận/huyện, đơn hàng...) đang là dữ liệu tĩnh và form chưa gửi đi đâu.

## Giao diện

**Trang chủ**

![Trang chủ](docs/home.jpg)

**Tra cứu vận đơn / Ước tính cước phí / Tìm kiếm bưu cục**

![Khu vực tra cứu](docs/search.jpg)

**Chân trang**

![Chân trang](docs/footer.jpg)

**Đăng nhập**

![Đăng nhập](docs/login.jpg)

**Đăng ký**

![Đăng ký](docs/signup.jpg)

> Các trang `/service`, `/service/admin` và `/service/transport-employee` hiện hiển thị gần như trống nên chưa có ảnh minh họa.

## Công nghệ

- [React 18](https://react.dev/) + [Vite 5](https://vitejs.dev/)
- [React Router v6](https://reactrouter.com/) – định tuyến
- [Tailwind CSS 3](https://tailwindcss.com/) cùng [Material Tailwind](https://www.material-tailwind.com/), [Flowbite React](https://flowbite-react.com/), [tw-elements-react](https://tw-elements.com/)
- [Framer Motion](https://www.framer.com/motion/) – hiệu ứng chuyển động
- Icon: Heroicons, react-icons, react-feather

## Chạy dự án

Yêu cầu: [Node.js](https://nodejs.org/) 18 trở lên.

```bash
npm install
npm run dev
```

Mở http://localhost:5173 trên trình duyệt.

Các lệnh khác:

| Lệnh | Mô tả |
| --- | --- |
| `npm run build` | Build bản production vào thư mục `dist/` |
| `npm run preview` | Chạy thử bản đã build |
| `npm run lint` | Kiểm tra code bằng ESLint |

## Các trang (routes)

| Đường dẫn | Trang | Trạng thái |
| --- | --- | --- |
| `/` | Landing page: giới thiệu, tra cứu / ước tính cước / tìm bưu cục, ưu điểm dịch vụ | Hoàn chỉnh phần giao diện |
| `/login` | Đăng nhập | Giao diện, chưa xử lý đăng nhập |
| `/signup` | Đăng ký | Giao diện, chưa xử lý đăng ký |
| `/feedback` | Gửi phản hồi | Giao diện |
| `/service` | Trang dịch vụ | Đang phát triển (hiện trống) |
| `/service/admin` | Trang quản trị | Mới có khung (navbar + thanh bên) |
| `/service/transport-employee` | Trang nhân viên vận chuyển | Mới có khung (navbar + thanh bên) |

## Cấu trúc thư mục

```
src/
├── App.jsx                  # Khai báo routes
├── main.jsx                 # Điểm khởi chạy
├── assets/                  # Hình ảnh, CSS
├── views/                   # Các trang: LandingPage, LoginPage, SignUpPage, Admin, TransportEmployee
└── components/
    ├── landingpages/        # Home, Features, Feedback, SearchPath
    ├── searchcards/         # CardSearch, EstimateFee, FindAdd, FeedbackCard
    ├── orderdetail/         # SearchOrderDetail (chi tiết đơn hàng)
    ├── service/             # ServicePage, LeftNavBar
    ├── navbars/             # IndexNavbars
    ├── footer/              # Footers
    └── effect/              # variants.js (animation variants cho Framer Motion)
```

## Hướng phát triển

- Xây dựng nội dung cho `/service`, trang Admin và Nhân viên vận chuyển
- Kết nối backend/API cho đăng nhập, tra cứu vận đơn, tính cước, tìm bưu cục
- Xử lý cảnh báo React: dùng `defaultValue` thay cho `selected` trên `<option>` trong `EstimateFee`
