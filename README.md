# Post2.html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>U Posts</title>
</head>
<body>

    <!-- ===== Top Navbar ===== -->
    <header>
        <div class="logo">
            <h2>U</h2>
        </div>

        <div class="search-bar">
            <input type="text" placeholder="Search...">
        </div>

        <nav>
            <a href="#">Help</a>
            <a href="#">Login</a>
            <img src="avatar.png" alt="User Avatar" width="40">
        </nav>
    </header>


    <!-- ===== Page Title ===== -->
    <section>
        <h1>U Posts</h1>
    </section>


    <!-- ===== Main Container ===== -->
    <div class="container">

        <!-- ===== Sidebar ===== -->
        <aside>
            <h3>Result:</h3>

            <label>Keywords:</label>
            <input type="text" placeholder="Search posts...">

            <br><br>

            <label>Category</label>
            <select>
                <option>All</option>
            </select>

            <br><br>

            <label>Specialty</label>
            <select>
                <option>All</option>
            </select>

            <br><br>

            <label>Level</label>
            <select>
                <option>All</option>
            </select>

            <br><br>

            <button>+ Create New Post</button>
        </aside>


        <!-- ===== Posts Section ===== -->
        <main>

            <!-- Top Controls -->
            <div class="posts-header">
                <h2>Posts</h2>

                <button>+ New Post</button>
                <button>Search</button>

                <label>Sort by:</label>
                <select>
                    <option>Most Recent</option>
                </select>
            </div>


            <!-- ===== Post 1 ===== -->
            <article class="post">

                <div class="post-header">
                    <img src="avatar.png" alt="User" width="50">
                    <div>
                        <h4>Ahmed K</h4>
                        <small>April 24, 2024</small>
                    </div>
                </div>

                <h3>Lecture 5 Notes <span>[Computer Science L2]</span></h3>

                <img src="post-image.png" alt="Post Image" width="300">

                <div class="file">
                    <a href="#">Lecture_5_Notes_CS_L2.pdf</a>
                </div>

                <div class="post-footer">
                    <button>💬</button>
                    <button>Edit</button>
                    <button>Delete</button>
                </div>

            </article>


            <!-- ===== Post 2 ===== -->
            <article class="post">

                <div class="post-header">
                    <img src="avatar.png" alt="User" width="50">
                    <div>
                        <h4>Ahmed K.</h4>
                        <small>April 23, 2024</small>
                    </div>
                </div>

                <h3>Exam Schedule <span>[Mathematics L2]</span></h3>

                <p>
                    Some of the current schedules for the midterm exam schedule,
                    I’ll sure sure late listed.
                </p>

                <div class="file">
                    <a href="#">Exam_Schedule_Math_L2.pdf</a>
                </div>

                <div class="post-footer">
                    <button>💬</button>
                    <button>Edit</button>
                    <button>Delete</button>
                </div>

            </article>


            <!-- ===== Post 3 ===== -->
            <article class="post">

                <div class="post-header">
                    <img src="avatar.png" alt="User" width="50">
                    <div>
                        <h4>Ahmed K.</h4>
                        <small>April 22, 2024</small>
                    </div>
                </div>

                <h3>Solution to Midterm Problems <span>[Physics L1]</span></h3>

                <p>Posts start at 6. tomorrow</p>

                <div class="file">
                    <a href="#">Midterm_Solutions_Physics_L1.pdf</a>
                </div>

                <div class="post-footer">
                    <button>💬</button>
                    <button>Edit</button>
                    <button>Delete</button>
                </div>

            </article>

        </main>

    </div>

</body>
</html>
