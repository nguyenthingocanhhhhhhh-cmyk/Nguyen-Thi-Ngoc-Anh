# Nguyen-Thi-Ngoc-Anh
// NgocAnh_Blog.jsx
// React single-file component (TailwindCSS required in parent project)
// How to use: import and render <NgocAnhBlog /> in your app. Customize the data below.

import React from 'react'

const posts = [
  {
    id: 1,
    title: 'Luyện Speaking: mẹo giữ bình tĩnh khi thi',
    excerpt: 'Một số chiến thuật tớ dùng để nói chậm, rõ và vẫn đủ dài cho Part 2...',
    date: 'Nov 10, 2025',
  },
  {
    id: 2,
    title: 'Vẽ màu nước: quy trình từ ý tưởng tới sản phẩm',
    excerpt: 'Quy trình tớ áp dụng khi vẽ từ 5 tuổi tới giờ, kèm mẹo bán tranh...',
    date: 'Oct 26, 2025',
  },
]

const portfolio = [
  { id: 1, title: 'Moon - tranh truyền thống', img: '/images/moon.jpg' },
  { id: 2, title: 'Sketch series', img: '/images/sketch.jpg' },
  { id: 3, title: 'IELTS notes cover', img: '/images/ielts.jpg' },
]

export default function NgocAnhBlog() {
  return (
    <div className="min-h-screen bg-gray-50 text-slate-900">
      <header className="bg-white border-b">
        <div className="max-w-4xl mx-auto px-6 py-6 flex items-center justify-between">
          <div className="flex items-center gap-4">
            <div className="w-12 h-12 rounded-full bg-gradient-to-br from-pink-300 to-violet-400 flex items-center justify-center text-white font-bold">NA</div>
            <div>
              <h1 className="text-xl font-semibold">Ngọc Anh</h1>
              <p className="text-sm text-slate-500">Art • IELTS • Life</p>
            </div>
          </div>
          <nav className="space-x-4 text-sm text-slate-600">
            <a href="#posts" className="hover:underline">Blog</a>
            <a href="#portfolio" className="hover:underline">Portfolio</a>
            <a href="#about" className="hover:underline">About</a>
            <a href="#contact" className="hover:underline">Contact</a>
          </nav>
        </div>
      </header>

      <main className="max-w-4xl mx-auto px-6 py-12">
        {/* Hero */}
        <section className="grid md:grid-cols-2 gap-8 items-center mb-12">
          <div>
            <h2 className="text-3xl font-extrabold">Chào cậu, tớ là Ngọc Anh <span className="text-pink-500">:3</span></h2>
            <p className="mt-3 text-slate-600">Vẽ, viết, và luyện IELTS. Ở đây tớ ghi lại mẹo, quá trình vẽ và mẩu chuyện đời sống — dành cho ai thích aesthetic nhẹ nhàng và học hiệu quả.</p>

            <div className="mt-6 flex gap-3">
              <a href="#posts" className="px-4 py-2 bg-pink-500 text-white rounded-lg text-sm">Xem bài viết</a>
              <a href="#contact" className="px-4 py-2 border rounded-lg text-sm">Liên hệ</a>
            </div>

            <div className="mt-6 text-sm text-slate-500">Follow: <a href="#" className="underline">TikTok</a> • <a href="#" className="underline">Instagram</a></div>
          </div>

          <div className="rounded-lg overflow-hidden shadow-lg bg-white p-4">
            <img src="/images/profile.jpg" alt="Ngọc Anh" className="w-full h-64 object-cover rounded-md" />
            <p className="text-xs text-slate-400 mt-2">Ảnh moodboard — thay bằng ảnh cậu thích</p>
          </div>
        </section>

        {/* Posts */}
        <section id="posts" className="mb-10">
          <h3 className="text-2xl font-bold mb-4">Bài mới nhất</h3>
          <div className="space-y-4">
            {posts.map(p => (
              <article key={p.id} className="bg-white border rounded-lg p-4 shadow-sm">
                <div className="flex justify-between items-start">
                  <div>
                    <h4 className="text-lg font-semibold">{p.title}</h4>
                    <p className="text-sm text-slate-500 mt-1">{p.excerpt}</p>
                  </div>
                  <time className="text-xs text-slate-400">{p.date}</time>
                </div>
                <div className="mt-3 text-sm">
                  <a href="#" className="text-pink-500 hover:underline">Đọc tiếp →</a>
                </div>
              </article>
            ))}
          </div>
        </section>

        {/* Portfolio */}
        <section id="portfolio" className="mb-10">
          <h3 className="text-2xl font-bold mb-4">Portfolio</h3>
          <div className="grid sm:grid-cols-3 gap-4">
            {portfolio.map(item => (
              <div key={item.id} className="bg-white rounded-lg overflow-hidden shadow-sm">
                <div className="h-36 bg-gray-100 flex items-center justify-center">
                  <img src={item.img} alt={item.title} className="object-cover h-full w-full" />
                </div>
                <div className="p-3">
                  <h5 className="font-medium">{item.title}</h5>
                </div>
              </div>
            ))}
          </div>
        </section>

        {/* Newsletter */}
        <section className="mb-10 bg-white border rounded-lg p-6 shadow-sm">
          <h4 className="text-lg font-semibold">Đăng ký nhận bài mới</h4>
          <p className="text-sm text-slate-500 mt-2">Nhập email để tớ gửi bài mới và mấy tips vẽ + IELTS.</p>
          <form className="mt-4 flex gap-2 max-w-md">
            <input type="email" placeholder="your@email.com" className="flex-1 border rounded-lg px-3 py-2 text-sm" />
            <button className="px-4 py-2 bg-pink-500 text-white rounded-lg text-sm">Đăng ký</button>
          </form>
        </section>

        {/* About */}
        <section id="about" className="mb-10">
          <h3 className="text-2xl font-bold mb-4">Về tớ</h3>
          <div className="bg-white border rounded-lg p-6 shadow-sm">
            <p className="text-slate-600">Tớ tên Ngọc Anh — thích ngủ, xem phim, ăn vặt và vẽ. Đang luyện IELTS, thích chia sẻ mẹo học và quy trình vẽ. Nếu cậu muốn hợp tác hoặc hỏi gì thì inbox tớ nhé.</p>
          </div>
        </section>

        {/* Contact */}
        <section id="contact" className="mb-16">
          <h3 className="text-2xl font-bold mb-4">Contact</h3>
          <div className="grid md:grid-cols-2 gap-6">
            <div className="bg-white border rounded-lg p-6 shadow-sm">
              <h5 className="font-semibold">Email</h5>
              <p className="text-sm text-slate-500 mt-2">youremail@example.com</p>

              <h5 className="font-semibold mt-4">Social</h5>
              <div className="mt-2 text-sm text-slate-600">
                <a href="#" className="block">TikTok</a>
                <a href="#" className="block">Instagram</a>
              </div>
            </div>

            <form className="bg-white border rounded-lg p-6 shadow-sm">
              <label className="block text-sm">Tên</label>
              <input className="w-full border rounded-md px-3 py-2 mt-1 text-sm" />
              <label className="block text-sm mt-3">Nội dung</label>
              <textarea className="w-full border rounded-md px-3 py-2 mt-1 text-sm h-24" />
              <div className="mt-4">
                <button className="px-4 py-2 bg-pink-500 text-white rounded-md text-sm">Gửi</button>
              </div>
            </form>
          </div>
        </section>
      </main>

      <footer className="bg-white border-t">
        <div className="max-w-4xl mx-auto px-6 py-6 text-sm text-slate-500">© {new Date().getFullYear()} Ngọc Anh • Designed with ❤️</div>
      </footer>
    </div>
  )
}
