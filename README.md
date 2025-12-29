# Process Matters Website

A professional website for Process Matters, a consulting firm that helps build the capacity of nonprofit advocacy groups.

**Tagline:** Aligning People with Purpose

## 🚀 Quick Start

### Local Development

1. **Install Ruby and Jekyll** (if not already installed):
   ```bash
   gem install bundler jekyll
   ```

2. **Install dependencies**:
   ```bash
   bundle install
   ```

3. **Run the development server**:
   ```bash
   bundle exec jekyll serve
   ```

4. **View the site**: Open `http://localhost:4000` in your browser

### Deploying to GitHub Pages

1. Push this repository to GitHub
2. Go to Settings > Pages
3. Select the branch to deploy from (usually `main`)
4. Your site will be live at `https://[username].github.io/[repository-name]/`

---

## 📝 How to Edit Content (For Non-Developers)

**Good news!** Most of the website content can be edited without touching HTML or CSS. Here's how:

### Editing Site-Wide Settings

Open `_config.yml` to change:
- Site title and tagline
- Contact information (email, phone, address)
- Social media links

### Editing Page Content

Open `_data/site_content.yml` to edit all the text on your pages:

#### Home Page Content
Look for the `home:` section to edit:
- Hero headline and subheadline
- Call-to-action buttons
- Introduction text
- Service descriptions
- Testimonial quote

#### Who We Are Page
Look for the `who_we_are:` section to edit:
- Page headline and subheadline
- Your story paragraphs
- Values and descriptions
- Approach text

#### What We Do Page
Look for the `what_we_do:` section to edit:
- Service descriptions
- What you offer for each service
- Expected outcomes
- How you work process steps

#### Who We Work With Page
Look for the `who_we_work_with:` section to edit:
- Introduction text
- Sectors you serve
- Organization types
- "Good fit" criteria
- Testimonials

#### Contact Page
Look for the `contact:` section to edit:
- Page headline
- Contact form labels
- What to expect text

### Editing Navigation

Open `_data/navigation.yml` to add, remove, or reorder menu items.

---

## 📁 File Structure

```
process-matters/
├── _config.yml           # Site settings (title, contact info)
├── _data/
│   ├── site_content.yml  # All page content (EDIT THIS FOR TEXT CHANGES)
│   └── navigation.yml    # Menu items
├── _includes/
│   ├── header.html       # Site header/navigation
│   └── footer.html       # Site footer
├── _layouts/
│   ├── default.html      # Base page template
│   └── page.html         # Page template
├── assets/
│   ├── css/
│   │   └── custom.css    # Custom styles
│   └── images/           # Place images here
├── index.html            # Home page
├── who-we-are.html       # Who We Are page
├── what-we-do.html       # What We Do page
├── who-we-work-with.html # Who We Work With page
├── contact.html          # Contact page
├── Gemfile               # Ruby dependencies
└── README.md             # This file
```

---

## 🎨 Design Notes

### Brand Colors
- **Primary Blue**: `#1e40af` (blue-800)
- **Accent Blue**: `#3b82f6` (blue-500)
- **Light Blue**: `#dbeafe` (blue-100)

### Typography
- Font: Inter (Google Fonts)
- Headers: Bold weights (600-800)
- Body: Regular weight (400)

### Styling
- Uses Tailwind CSS via CDN for styling
- Custom styles in `assets/css/custom.css`
- Mobile-responsive design

---

## ✉️ Contact Form Setup

The contact form uses [Formspree](https://formspree.io/) for form processing. To set it up:

1. Create a free account at [formspree.io](https://formspree.io/)
2. Create a new form and copy your form ID
3. Open `contact.html` and find this line:
   ```html
   <form action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
   ```
4. Replace `YOUR_FORM_ID` with your actual Formspree form ID

Alternative form services:
- [Netlify Forms](https://www.netlify.com/products/forms/) (if hosting on Netlify)
- [Basin](https://usebasin.com/)
- [FormKeep](https://formkeep.com/)

---

## 🔧 Advanced Customization

### Adding New Pages

1. Create a new HTML file in the root directory
2. Add front matter at the top:
   ```yaml
   ---
   layout: default
   title: Your Page Title
   permalink: /your-page-url/
   ---
   ```
3. Add your content below the front matter
4. Add the page to navigation in `_data/navigation.yml`

### Changing Colors

The primary brand colors are defined in `_layouts/default.html` in the Tailwind configuration:

```javascript
tailwind.config = {
  theme: {
    extend: {
      colors: {
        primary: {
          // Edit these color values
        }
      }
    }
  }
}
```

### Adding Images

1. Place images in `assets/images/`
2. Reference them in your content:
   ```html
   <img src="{{ '/assets/images/your-image.jpg' | relative_url }}" alt="Description">
   ```

---

## 📱 Mobile Responsiveness

The site is fully responsive and includes:
- Mobile navigation menu (hamburger icon)
- Responsive grid layouts
- Adjusted typography for smaller screens
- Touch-friendly buttons and links

---

## 🆘 Need Help?

If you need assistance:
1. Check [Jekyll Documentation](https://jekyllrb.com/docs/)
2. Review [GitHub Pages Documentation](https://docs.github.com/en/pages)
3. For Tailwind CSS questions: [Tailwind Docs](https://tailwindcss.com/docs)

---

## 📄 License

This website template is provided for Process Matters. Please customize as needed for your organization.
