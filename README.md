<h1>🚀 Django Social Platform</h1>

<p>
  A modern <b>Django-based social platform</b> built with <b>Tailwind CSS</b>, featuring authentication, user profiles,
  followers, and a dynamic feed system.
</p>

<p>
  Designed to demonstrate real-world backend logic, user relationships, and responsive UI integration.
</p>

<hr/>

<h2>🌟 Features</h2>
<ul>
  <li>🔐 <b>User Authentication</b> (django-allauth)</li>
  <li>📧 <b>Email Verification</b></li>
  <li>👤 <b>User Profiles &amp; Avatars</b></li>
  <li>🤝 <b>Followers System</b></li>
  <li>📰 <b>Feed with Posts</b></li>
  <li>📱 <b>Responsive UI</b> (Tailwind CSS)</li>
  <li>🖼 <b>Media Uploads</b></li>
</ul>

<h2>🛠 Tech Stack</h2>
<ul>
  <li><b>Python / Django</b></li>
  <li><b>Tailwind CSS</b></li>
  <li><b>Django Allauth</b></li>
  <li><b>SQLite</b> (PostgreSQL-ready)</li>
  <li><b>Django Templates</b></li>
  <li><b>JavaScript</b></li>
</ul>

<h2>📂 Project Structure</h2>
<pre>
feed/        Post &amp; feed logic
profiles/    User profiles
followers/   Follow system
frontend/    Tailwind source files
til/         Static files
manage.py    Django entry
</pre>

<h2>⚡ Installation</h2>
<pre>
git clone https://github.com/EraCodeX/django-social-platform.git
cd django-social-platform

python -m venv venv
venv\Scripts\activate   # Windows
pip install -r requirements.txt

python manage.py migrate
python manage.py runserver
</pre>

<h2>🎨 Run Tailwind CSS</h2>
<pre>
cd frontend
npx tailwindcss -i ./styles/styles.css -o ../til/static/css/main.css --watch
</pre>

<h2>🎯 Purpose</h2>
<ul>
  <li>Secure authentication flows</li>
  <li>User-to-user relationships</li>
  <li>Feed-based content system</li>
  <li>Backend + frontend integration</li>
  <li>Scalable Django structure</li>
</ul>

<h2>👩‍💻 Author</h2>
<p>
  <b>Era Hidaj</b><br/>
  Frontend Engineer / Web Developer<br/>
  GitHub: <a href="https://github.com/EraCodeX">https://github.com/EraCodeX</a>
</p>

<h2>⭐ Why this project stands out</h2>
<ul>
  <li>Real social platform logic</li>
  <li>Authentication &amp; permissions</li>
  <li>Follower relationships</li>
  <li>Feed architecture</li>
  <li>Clean Tailwind UI</li>
  <li>Recruiter-friendly documentation</li>
</ul>

<h2>📌 Next Steps (optional)</h2>
<ul>
  <li>Add comments &amp; likes</li>
  <li>Add notifications</li>
  <li>Add REST API (Django REST Framework)</li>
  <li>Deploy to VPS / Render / Railway</li>
</ul>

