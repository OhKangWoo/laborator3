# Lucrarea de laborator nr. 3 – Dezvoltarea unei teme WordPress simple

## 1. Cum a fost rulat proiectul

WordPress este instalat local folosind XAMPP, cu toate fișierele site-ului aflate direct în `C:\xampp\htdocs\`. Am pornit modulele **Apache** și **MySQL** din XAMPP Control Panel, după care am accesat panoul de administrare la adresa `http://localhost/wp-admin`.

Primul lucru a fost activarea modului de depanare. Am deschis fișierul `C:\xampp\htdocs\wp-config.php` și am adăugat linia:

```php
define('WP_DEBUG', true);
```

![](1.png)

Aceasta face ca WordPress să afișeze erorile PHP direct în browser pe parcursul dezvoltării, ceea ce a ajutat mult la depistarea greșelilor.

Am navigat în `C:\xampp\htdocs\wp-content\themes\` și am creat un folder nou numit `usm-theme`. În acest folder am creat pe rând toate fișierele temei folosind VS Code. După ce toate fișierele au fost gata, am mers în `Appearance → Themes`, am găsit **USM Theme** și am apăsat **Activate**. Site-ul a devenit vizibil la `http://localhost/` cu noua temă aplicată.

![](2.png)

## 2. Descrierea lucrării de laborator

Scopul lucrării a fost crearea unei teme WordPress personalizate de la zero, înțelegând structura minimă obligatorie și modul în care funcționează ierarhia de șabloane.

Am creat în total 11 fișiere în folderul `C:\xampp\htdocs\wp-content\themes\usm-theme\`:

| Fișier | Rol |
|---|---|
| `style.css` | Metadatele temei + toate stilurile CSS |
| `index.php` | Șablonul principal – afișează ultimele 5 postări |
| `header.php` | Antetul HTML comun tuturor paginilor |
| `footer.php` | Subsolul HTML comun tuturor paginilor |
| `sidebar.php` | Bara laterală cu widget-uri |
| `single.php` | Șablonul pentru o postare individuală |
| `page.php` | Șablonul pentru paginile statice |
| `archive.php` | Șablonul pentru arhive (categorii, tag-uri, date) |
| `comments.php` | Secțiunea de comentarii și formularul de răspuns |
| `functions.php` | Înregistrarea stilurilor, meniului, sidebar-ului |
| `screenshot.png` | Imaginea de previzualizare a temei (1200×900px) |


## 3. Documentație pentru temă

### Structura directorului

```
usm-theme/
├── style.css        ← obligatoriu (metadate temă + CSS)
├── index.php        ← obligatoriu (șablon principal)
├── header.php
├── footer.php
├── sidebar.php
├── single.php
├── page.php
├── archive.php
├── comments.php
├── functions.php
└── screenshot.png
```

![](3.png)

### `style.css`

Primul fișier creat. Comentariul de la început este citit de WordPress pentru a recunoaște și înregistra tema. Fără blocul de metadate, tema nu apare în `Appearance → Themes`. După metadate am adăugat toate stilurile CSS ale temei.

```css
/*
Theme Name: USM Theme
Theme URI: https://localhost
Author: Student USM
Author URI: https://localhost
Description: O tema WordPress simpla creata in cadrul lucrarii de laborator nr. 3
Version: 1.0
License: GNU General Public License v2 or later
License URI: http://www.gnu.org/licenses/gpl-2.0.html
Text Domain: usm-theme
*/

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    font-size: 16px;
    line-height: 1.6;
    color: #333;
    background-color: #f5f5f5;
}

a {
    color: #0073aa;
    text-decoration: none;
}

a:hover {
    text-decoration: underline;
}

.container {
    max-width: 1100px;
    margin: 0 auto;
    padding: 0 20px;
}

.content-area {
    display: flex;
    gap: 30px;
    padding: 30px 0;
}

.main-content {
    flex: 1;
}

#site-header {
    background-color: #0073aa;
    color: #fff;
    padding: 20px 0;
}

#site-header h1 a {
    color: #fff;
    font-size: 28px;
}

#site-header .site-description {
    color: #cce5f0;
    font-size: 14px;
}

#site-navigation {
    background-color: #005a87;
    padding: 10px 0;
}

#site-navigation ul {
    list-style: none;
    display: flex;
    gap: 5px;
}

#site-navigation ul li a {
    color: #fff;
    padding: 8px 15px;
    display: block;
    border-radius: 3px;
}

#site-navigation ul li a:hover {
    background-color: #0073aa;
    text-decoration: none;
}

.post {
    background: #fff;
    padding: 25px;
    margin-bottom: 25px;
    border-radius: 5px;
    border: 1px solid #ddd;
}

.post-title {
    font-size: 22px;
    margin-bottom: 10px;
}

.post-meta {
    color: #777;
    font-size: 13px;
    margin-bottom: 15px;
}

.post-content {
    line-height: 1.8;
}

.post-thumbnail {
    margin-bottom: 15px;
}

.post-thumbnail img {
    max-width: 100%;
    height: auto;
    border-radius: 3px;
}

.read-more {
    display: inline-block;
    margin-top: 15px;
    padding: 8px 18px;
    background-color: #0073aa;
    color: #fff;
    border-radius: 3px;
}

.read-more:hover {
    background-color: #005a87;
    text-decoration: none;
}

#sidebar {
    width: 280px;
    flex-shrink: 0;
}

.widget {
    background: #fff;
    padding: 20px;
    margin-bottom: 20px;
    border-radius: 5px;
    border: 1px solid #ddd;
}

.widget-title {
    font-size: 16px;
    font-weight: bold;
    margin-bottom: 12px;
    padding-bottom: 8px;
    border-bottom: 2px solid #0073aa;
}

.widget ul {
    list-style: none;
}

.widget ul li {
    padding: 5px 0;
    border-bottom: 1px solid #f0f0f0;
}

.widget ul li a {
    color: #333;
}

.comments-area {
    background: #fff;
    padding: 25px;
    margin-top: 25px;
    border-radius: 5px;
    border: 1px solid #ddd;
}

.comments-title {
    font-size: 20px;
    margin-bottom: 20px;
}

.comment {
    padding: 15px;
    margin-bottom: 15px;
    border-left: 3px solid #0073aa;
    background: #f9f9f9;
}

.comment-author {
    font-weight: bold;
    margin-bottom: 5px;
}

.comment-meta {
    font-size: 12px;
    color: #777;
    margin-bottom: 10px;
}

.comment-form input,
.comment-form textarea {
    width: 100%;
    padding: 10px;
    margin-bottom: 12px;
    border: 1px solid #ddd;
    border-radius: 3px;
    font-size: 14px;
}

.comment-form textarea {
    height: 120px;
    resize: vertical;
}

.comment-form input[type="submit"] {
    width: auto;
    background-color: #0073aa;
    color: #fff;
    border: none;
    cursor: pointer;
    padding: 10px 25px;
}

#site-footer {
    background-color: #333;
    color: #ccc;
    text-align: center;
    padding: 20px 0;
    margin-top: 30px;
    font-size: 14px;
}

#site-footer a {
    color: #aaa;
}

.posts-navigation,
.post-navigation {
    margin-top: 20px;
    display: flex;
    justify-content: space-between;
}

.nav-previous a,
.nav-next a {
    padding: 8px 15px;
    background: #0073aa;
    color: #fff;
    border-radius: 3px;
}

.archive-header {
    background: #fff;
    padding: 20px 25px;
    margin-bottom: 25px;
    border-radius: 5px;
    border: 1px solid #ddd;
}

.archive-title {
    font-size: 24px;
    color: #0073aa;
}

.no-results {
    background: #fff;
    padding: 30px;
    text-align: center;
    border-radius: 5px;
    border: 1px solid #ddd;
}
```


### `functions.php`

Am creat acest fișier pentru a înregistra stilurile temei și a activa funcționalitățile necesare. WordPress îl încarcă automat la fiecare cerere, înaintea oricărui șablon.

```php
<?php

// Incarcarea stilurilor temei
function usm_theme_scripts() {
    wp_enqueue_style('usm-theme-style', get_stylesheet_uri(), array(), '1.0');
}
add_action('wp_enqueue_scripts', 'usm_theme_scripts');

// Suport pentru caracteristici WordPress
function usm_theme_setup() {
    add_theme_support('title-tag');
    add_theme_support('post-thumbnails');
    register_nav_menus(array(
        'primary' => 'Meniu principal',
    ));
    add_theme_support('automatic-feed-links');
    add_theme_support('html5', array('comment-list', 'comment-form', 'search-form', 'gallery', 'caption'));
}
add_action('after_setup_theme', 'usm_theme_setup');

// Inregistrarea zonei de widget-uri (sidebar)
function usm_theme_widgets_init() {
    register_sidebar(array(
        'name'          => 'Bara laterala',
        'id'            => 'sidebar-1',
        'description'   => 'Zona de widget-uri pentru bara laterala',
        'before_widget' => '<div class="widget">',
        'after_widget'  => '</div>',
        'before_title'  => '<h3 class="widget-title">',
        'after_title'   => '</h3>',
    ));
}
add_action('widgets_init', 'usm_theme_widgets_init');

// Callback pentru afisarea comentariilor
function usm_comment($comment, $args, $depth) {
    ?>
    <li id="comment-<?php comment_ID(); ?>" <?php comment_class('comment'); ?>>
        <div class="comment-author"><?php echo esc_html(get_comment_author()); ?></div>
        <div class="comment-meta">
            <?php echo esc_html(get_comment_date()); ?> la <?php echo esc_html(get_comment_time()); ?>
        </div>
        <div class="comment-body"><?php comment_text(); ?></div>
        <?php
        comment_reply_link(array_merge($args, array(
            'depth' => $depth,
            'max_depth' => $args['max_depth']
        )));
        ?>
    </li>
    <?php
}
```


### `header.php`

Conține tot codul HTML de la `<!DOCTYPE html>` până la deschiderea zonei de conținut principal. Am mutat aici codul antetului din `index.php` și de acum îl includ în toate șabloanele cu `get_header()`. Funcția `wp_head()` este obligatorie – prin ea WordPress injectează stilurile și scripturile în pagină.

```php
<!DOCTYPE html>
<html <?php language_attributes(); ?>>
<head>
    <meta charset="<?php bloginfo('charset'); ?>">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title><?php wp_title('|', true, 'right'); ?><?php bloginfo('name'); ?></title>
    <?php wp_head(); ?>
</head>
<body <?php body_class(); ?>>

<header id="site-header">
    <div class="container">
        <h1><a href="<?php echo home_url('/'); ?>"><?php bloginfo('name'); ?></a></h1>
        <p class="site-description"><?php bloginfo('description'); ?></p>
    </div>
</header>

<nav id="site-navigation">
    <div class="container">
        <?php
        wp_nav_menu(array(
            'theme_location' => 'primary',
            'fallback_cb'    => false,
        ));
        ?>
    </div>
</nav>

<div class="container">
    <div class="content-area">
        <main class="main-content">
```


### `footer.php`

Închide tag-urile deschise în `header.php` și afișează subsolul site-ului. Funcția `wp_footer()` este obligatorie – fără ea scripturile WordPress și ale plugin-urilor nu se încarcă.

```php
        </main>
    </div>
</div>

<footer id="site-footer">
    <div class="container">
        <p>&copy; <?php echo date('Y'); ?> <?php bloginfo('name'); ?>. Realizat cu WordPress.</p>
    </div>
</footer>

<?php wp_footer(); ?>
</body>
</html>
```


### `sidebar.php`

Afișează widget-urile înregistrate în zona `sidebar-1`. Dacă nu există widget-uri adăugate din panoul de administrare, afișează categoriile și arhivele ca fallback implicit.

```php
<aside id="sidebar">
    <?php if (is_active_sidebar('sidebar-1')) : ?>
        <?php dynamic_sidebar('sidebar-1'); ?>
    <?php else : ?>
        <div class="widget">
            <h3 class="widget-title">Categorii</h3>
            <ul><?php wp_list_categories(array('title_li' => '')); ?></ul>
        </div>
        <div class="widget">
            <h3 class="widget-title">Postari recente</h3>
            <ul><?php wp_get_archives(array('type' => 'postbypost', 'limit' => 5)); ?></ul>
        </div>
    <?php endif; ?>
</aside>
```


### `index.php`

Șablonul principal al temei. Afișează ultimele 5 postări publicate folosind bucla WordPress prin `WP_Query`. Include `header.php`, `footer.php` și `sidebar.php` cu funcțiile dedicate.

```php
<?php get_header(); ?>

<?php
$args = array(
    'posts_per_page' => 5,
    'post_status'    => 'publish',
);
$query = new WP_Query($args);

if ($query->have_posts()) :
    while ($query->have_posts()) :
        $query->the_post();
?>
        <article id="post-<?php the_ID(); ?>" <?php post_class('post'); ?>>
            <h2 class="post-title">
                <a href="<?php the_permalink(); ?>"><?php the_title(); ?></a>
            </h2>
            <div class="post-meta">
                Publicat pe <?php the_date(); ?> de <?php the_author(); ?>
            </div>
            <?php if (has_post_thumbnail()) : ?>
                <div class="post-thumbnail">
                    <?php the_post_thumbnail('medium'); ?>
                </div>
            <?php endif; ?>
            <div class="post-content">
                <?php the_excerpt(); ?>
            </div>
            <a href="<?php the_permalink(); ?>" class="read-more">Citeste mai mult</a>
        </article>
<?php
    endwhile;
    wp_reset_postdata();
else :
?>
    <div class="no-results">
        <p>Nu exista postari inca.</p>
    </div>
<?php endif; ?>

<?php get_footer(); ?>
```


### `single.php`

WordPress folosește acest șablon automat când un vizitator accesează o postare individuală. Afișează conținutul complet al postării, navigația anterioară/următoare și secțiunea de comentarii prin `comments_template()`.

```php
<?php get_header(); ?>

<?php if (have_posts()) : while (have_posts()) : the_post(); ?>

<article id="post-<?php the_ID(); ?>" <?php post_class('post'); ?>>
    <h1 class="post-title"><?php the_title(); ?></h1>
    <div class="post-meta">
        Publicat pe <?php the_date(); ?> de <?php the_author(); ?>
        | Categorii: <?php the_category(', '); ?>
    </div>
    <?php if (has_post_thumbnail()) : ?>
        <div class="post-thumbnail"><?php the_post_thumbnail('large'); ?></div>
    <?php endif; ?>
    <div class="post-content"><?php the_content(); ?></div>
</article>

<div class="post-navigation">
    <div class="nav-previous"><?php previous_post_link('%link', '&laquo; Postarea anterioara'); ?></div>
    <div class="nav-next"><?php next_post_link('%link', 'Postarea urmatoare &raquo;'); ?></div>
</div>

<?php comments_template(); ?>

<?php endwhile; endif; ?>

<?php get_footer(); ?>
```


### `page.php`

Similar cu `single.php`, dar destinat paginilor statice create din `Pages → Add New`. Nu afișează data, autorul sau categoriile, deoarece acestea nu sunt relevante pentru o pagină statică.

```php
<?php get_header(); ?>

<?php if (have_posts()) : while (have_posts()) : the_post(); ?>

<article id="page-<?php the_ID(); ?>" <?php post_class('post'); ?>>
    <h1 class="post-title"><?php the_title(); ?></h1>
    <div class="post-content"><?php the_content(); ?></div>
</article>

<?php comments_template(); ?>

<?php endwhile; endif; ?>

<?php get_footer(); ?>
```


### `archive.php`

Este folosit când un vizitator accesează o categorie, un tag sau o arhivă după dată. Titlul arhivei este generat dinamic în funcție de tipul paginii cu funcțiile `single_cat_title()`, `single_tag_title()` sau `get_the_date()`.

```php
<?php get_header(); ?>

<div class="archive-header">
    <h1 class="archive-title">
        <?php
        if (is_category()) {
            echo 'Categoria: ' . single_cat_title('', false);
        } elseif (is_tag()) {
            echo 'Tag: ' . single_tag_title('', false);
        } elseif (is_month()) {
            echo 'Arhiva: ' . get_the_date('F Y');
        } else {
            echo 'Arhiva';
        }
        ?>
    </h1>
</div>

<?php if (have_posts()) : while (have_posts()) : the_post(); ?>

<article id="post-<?php the_ID(); ?>" <?php post_class('post'); ?>>
    <h2 class="post-title">
        <a href="<?php the_permalink(); ?>"><?php the_title(); ?></a>
    </h2>
    <div class="post-meta">
        Publicat pe <?php the_date(); ?> de <?php the_author(); ?>
    </div>
    <div class="post-content"><?php the_excerpt(); ?></div>
    <a href="<?php the_permalink(); ?>" class="read-more">Citeste mai mult</a>
</article>

<?php endwhile; ?>

<div class="posts-navigation">
    <div class="nav-previous"><?php next_posts_link('&laquo; Postari mai vechi'); ?></div>
    <div class="nav-next"><?php previous_posts_link('Postari mai noi &raquo;'); ?></div>
</div>

<?php else : ?>
    <div class="no-results"><p>Nu exista postari in aceasta arhiva.</p></div>
<?php endif; ?>

<?php get_footer(); ?>
```


### `comments.php`

Gestionează afișarea comentariilor existente și a formularului pentru comentarii noi. Este inclus în `single.php` și `page.php` prin apelul `comments_template()`. Folosește funcția `usm_comment()` definită în `functions.php` pentru a personaliza structura HTML a fiecărui comentariu.

```php
<?php if (post_password_required()) return; ?>

<div class="comments-area">

    <?php if (have_comments()) : ?>
        <h2 class="comments-title">
            <?php comments_number('Niciun comentariu', 'Un comentariu', '% comentarii'); ?>
        </h2>

        <ol class="comment-list">
        <?php
        wp_list_comments(array(
            'callback' => 'usm_comment',
            'style'    => 'ol',
        ));
        ?>
        </ol>

        <?php the_comments_navigation(); ?>

    <?php endif; ?>

    <?php if (comments_open()) : ?>
        <?php
        comment_form(array(
            'title_reply'  => 'Lasa un comentariu',
            'label_submit' => 'Trimite comentariul',
        ));
        ?>
    <?php else : ?>
        <p>Comentariile sunt inchise.</p>
    <?php endif; ?>

</div>
```


## 4. Exemple de utilizare a temei

**Pagina principală** (`http://localhost/`) afișează ultimele 5 postări cu titlu, dată, autor, imagine reprezentativă și rezumat. Fiecare postare are un buton „Citeste mai mult" care duce la postarea completă.

**Postare individuală** – la click pe titlul sau butonul unei postări, WordPress a încărcat automat `single.php` cu conținutul complet, navigația anterioară/următoare și secțiunea de comentarii dedesubt.

**Pagini statice** – paginile create din `Pages → Add New` au folosit `page.php`, afișând doar titlul și conținutul, fără data publicării sau categorii.

**Arhive** – accesând o categorie din bara laterală, WordPress a încărcat `archive.php` cu titlul categoriei generat automat și lista postărilor din ea.


## 5. Răspunsuri la întrebările de control

**1. Care sunt cele două fișiere obligatorii pentru orice temă WordPress?**

`style.css` și `index.php`. Fișierul `style.css` trebuie să conțină comentariul cu metadatele temei (`Theme Name`, `Author` etc.) la începutul său – fără acesta WordPress nu recunoaște folderul ca temă validă și nu o afișează în `Appearance → Themes`. Fișierul `index.php` este șablonul de rezervă folosit când nu există un șablon mai specific; fără el tema nu poate fi activată.

**2. Cum se includ părțile comune ale șabloanelor (header, footer, sidebar)?**

Se folosesc funcțiile dedicate WordPress:

```php
get_header();   // include fișierul header.php
get_footer();   // include fișierul footer.php
get_sidebar();  // include fișierul sidebar.php
```

Aceste funcții nu sunt simple `include()` – ele declanșează și hook-urile `wp_head()` respectiv `wp_footer()`, prin care WordPress și plugin-urile injectează stiluri și scripturi. Fără aceste hook-uri în header și footer, tema nu ar funcționa corect cu niciun plugin.

**3. Care este diferența dintre `index.php`, `single.php` și `page.php`?**

`index.php` este șablonul general, folosit pe pagina principală pentru a lista mai multe postări. `single.php` este folosit exclusiv când se accesează o singură postare de tip `post` – afișează conținutul complet, nu rezumatul. `page.php` este echivalentul pentru paginile statice create din meniul `Pages` – acestea nu au dată de publicare, autor sau categorii vizibile de obicei. WordPress alege automat șablonul corect urmând ierarhia de șabloane: dacă există `single.php`, îl folosește pentru postări; dacă nu, cade pe `index.php`.

**4. Care este rolul fișierului `functions.php` într-o temă?**

`functions.php` funcționează ca un plugin propriu al temei – WordPress îl încarcă automat la fiecare cerere, înaintea oricărui șablon. Prin el am înregistrat stilurile CSS cu `wp_enqueue_style()`, am activat suportul pentru imagini reprezentative și tag-ul `<title>` cu `add_theme_support()`, am înregistrat meniul de navigație cu `register_nav_menus()` și zona de widget-uri cu `register_sidebar()`. Tot aici am definit funcția callback `usm_comment()` pentru afișarea personalizată a comentariilor.

---

## 6. Lista surselor utilizate

- [WordPress Theme Handbook](https://developer.wordpress.org/themes/) – documentația oficială pentru dezvoltarea temelor WordPress
- [Template Hierarchy](https://developer.wordpress.org/themes/basics/template-hierarchy/) – explicația ierarhiei de șabloane și ordinea în care WordPress le selectează
- [WordPress Function Reference](https://developer.wordpress.org/reference/) – referința completă a funcțiilor WordPress folosite în temă
- [wp_enqueue_style()](https://developer.wordpress.org/reference/functions/wp_enqueue_style/) – documentația funcției de încărcare a stilurilor
- [register_sidebar()](https://developer.wordpress.org/reference/functions/register_sidebar/) – documentația pentru înregistrarea zonelor de widget-uri

---

## 7. Alte aspecte importante

### Ierarhia șabloanelor WordPress

WordPress nu folosește un singur fișier pentru toate paginile. În funcție de ce accesează vizitatorul, alege primul șablon disponibil din ierarhie:

```
Postare individuală:  single.php → index.php
Pagină statică:       page.php   → index.php
Categorie:            category.php → archive.php → index.php
Tag:                  tag.php → archive.php → index.php
Pagina principală:    home.php → index.php
```

În temă nu există `home.php` sau `category.php`, deci WordPress a căzut pe `index.php` respectiv `archive.php`, ceea ce este suficient pentru o temă simplă.

### De ce `wp_head()` și `wp_footer()` sunt obligatorii

`wp_head()` în `header.php` și `wp_footer()` în `footer.php` sunt hook-uri prin care WordPress și orice plugin instalat pot injecta CSS și JavaScript în pagină. Dacă lipsesc, stilurile temei pot să nu se încarce corect și plugin-urile nu vor funcționa.

### Modul de depanare în XAMPP

Pe parcursul dezvoltării temei, linia `define('WP_DEBUG', true);` din `wp-config.php` a afișat imediat orice eroare PHP în browser, ceea ce a simplificat mult corectarea greșelilor de sintaxă sau a funcțiilor scrise greșit.