🌐 Pylon — Smart Scholarship Finder (HTML + CSS + JavaScript)

Pylon is a simple yet powerful web application that helps students discover scholarships they are eligible for. Built entirely using HTML, CSS, and basic JavaScript, Pylon focuses on clean UI, smooth animations, and efficient matching logic — all without using any external frameworks.

🚀 Live Demo

👉 Add your deployed Vercel link here
https://pylon-scholarship.vercel.app (example placeholder)

🎯 Features
🔍 Smart Scholarship Matching

Filters scholarships based on:

Age

GPA

Annual income

Field of study

Caste category

Residency status

🎨 Modern UI & Smooth Experience

Gradient header with scroll effects

Soft transitions for page sections

Highlighted navigation links

Loading animation for results

Responsive layout across devices

⚡ Dynamic Results Rendering

Scholarships are generated as interactive cards showing:

Name

Amount

Field

Overview

Requirements

Direct "Apply Now" button

🛠️ Tech Stack

HTML5 – Page structure

CSS3 – Custom UI, animations & responsiveness

JavaScript (Vanilla) –

DOM manipulation

Form handling

Filtering logic

Dynamic content rendering

Page transition effects

No React, no Tailwind, no frameworks — just pure web fundamentals.

📁 Project Structure
Pylon/
│── index.html
│── about.html
│── scholarship.html
│── contact.html
│── /styles
│     └── style.css
│── /scripts
│     └── script.js
└── /images
      └── logo.png

🧠 How It Works

User submits details through the scholarship filter form.

JavaScript compares inputs with a predefined list of scholarships.

Matching scholarships are displayed with details and application links.

Smooth animations enhance user experience throughout.

📝 Sample Code Snippet (Filtering Logic)
function findMatchingScholarships(criteria) {
    return scholarships.filter(scholarship => {
        if (criteria.age > scholarship.maxAge) return false;
        if (criteria.income > scholarship.maxIncome) return false;
        if (scholarship.field !== criteria.studyField) return false;
        if (criteria.gpa < scholarship.minGPA) return false;
        if (scholarship.residency !== criteria.residency) return false;

        if (criteria.caste !== "Any" && scholarship.category !== "Any") {
            return criteria.caste === scholarship.category;
        }

        return true;
    });
}
🧩 Future Enhancements

Add backend & database to store scholarships

Admin panel for adding/updating entries

Student accounts & saved scholarship lists

Mobile app version

More advanced AI-based matching

🤝 Contributions

Pull requests are welcome. Feel free to suggest improvements or new features!

📬 Contact

Developer: Muhammed Sinan M
Email: muhammadsinan.m67@gmail.com

GitHub: https://github.com/sidoxsinu/Pylon