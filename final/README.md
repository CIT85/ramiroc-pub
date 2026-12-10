
# Project: Path to becoming a Professional Engineer (PE)

**Description:** A resource website designed to help engineering students and aspiring Professional Engineers understand the process of obtaining their FE/EIT certification and eventually becoming a licensed Professional Engineer (PE). The website will organize licensing requirements, exam information, study materials, and useful resources in one place.

**Key Facts/Inspiration:**
1. Personal Experience: I passed my FE exam in electrical engineering and am now interested in pursuing my PE license. However, I am still learning about the experience requirements, application process, and qualifications. I figured creating this website would be a good way to research the process while helping others who might have the same questions. I also want to explore how attending an ABET-accredited engineering program can affect eligibility for certain engineering careers and licensing requirements, including the FE exam.
2. FE/EIT: The Fundamentals of Engineering (FE) exam is generally the first step toward professional licensure. Passing the exam can lead to Engineer-in-Training (EIT) certification, depending on the state's requirements.
3. PE Licensure: Becoming a licensed Professional Engineer involves passing the PE exam, gaining qualifying engineering experience, and meeting state-specific requirements. I want to research what counts as qualifying experience, when someone can take the PE exam, and what resources are available to prepare.

## Page 1: Home
```text
From Graduate to PE: Your Roadmap to Engineering Licensure

Navigating the path to becoming a licensed Professional Engineer (PE) is one of the most rewarding investments you can make in your engineering career. Licensure opens doors to higher leadership roles, allows you to seal and sign engineering designs, and grants the authority to offer services directly to the public. The journey requires a clear understanding of exam requirements, qualifying work experience, and state-specific regulations, starting with the foundational step of passing the Fundamentals of Engineering (FE) exam.

Whether you are an engineering student preparing for your senior year or an early-career engineer looking to advance, having a structured strategy is essential. Achieving Engineer-in-Training (EIT) certification proves your mastery of fundamental engineering principles and lays the groundwork for full PE licensure down the road. Our guide breaks down each stage of the process, providing the clarity and resources you need to stay on track.

General Steps Toward Professional Licensure:

- **Earn an ABET-Accredited Degree:** Complete a bachelor’s degree in engineering from an ABET-accredited program (or meet equivalent state board educational requirements).
- **Pass the FE Exam:** Take and pass the computer-based Fundamentals of Engineering (FE) exam administered by NCEES.
- **Obtain EIT Certification:** Apply for Engineer-in-Training (EIT) / Engineering Intern (EI) certification through your state licensing board.
- **Gain Qualifying Work Experience:** Work under the supervision of a licensed PE to gain the required progressive engineering experience (typically 4 years).
- **Pass the PE Exam:** Prepare for and pass the Principles and Practice of Engineering (PE) exam in your chosen discipline.
- **Submit Your PE Application:** Complete your state board’s licensure application, providing verified work experience, professional references, and passing exam records.
```

## Page 2: About / Resources
```text
Master the Process: FE & PE Exam Preparation and Resources

Preparing for engineering licensure exams requires targeted study habits, quality reference materials, and a clear understanding of your jurisdiction's rules. While the core FE and PE exams are standardized nationally by the National Council of Examiners for Engineering and Surveying (NCEES), state licensing boards dictate the exact requirements for experience, references, and additional state-specific exams. Getting familiar with your target state's board guidelines early prevents unnecessary delays when you are ready to submit your license application.

If you are licensing in California, there are a few extra considerations to keep in mind. The California Board for Professional Engineers, Land Surveyors, and Geologists (BPELSG) allows candidates to take the PE exam prior to completing the full four years of qualifying experience, though full licensure still requires meeting the experience threshold. Additionally, Civil Engineering applicants in California must pass two extra state-specific examinations—Engineering Surveying and Seismic Principles—in addition to the standard NCEES PE Civil exam.

Essential Public Resources & Links:

- **NCEES Official Portal:** The central hub for exam registration, purchasing official practice exams, downloading exam reference handbooks, and managing your NCEES account.
  - Link: [NCEES Home](https://ncees.org/)
- **NCEES Exam Specifications:** Detailed outlines of topic distributions and exam formats for all discipline-specific FE and PE exams.
  - Link: [NCEES Engineering Exams](https://ncees.org/exams/)
- **California BPELSG Board:** Official rules, application guidelines, EIT certification details, and California-specific exam requirements.
  - Link: [California BPELSG Board](https://www.bpelsg.ca.gov/)
- **Free & Low-Cost Study Materials:**
  - **FE Reference Handbook:** Download the free official FE Reference Handbook PDF directly from your NCEES account to practice using the exact searchable reference you'll have on exam day.
  - **State Board Guidelines:** Always check your local state licensing board's website for specific rules regarding experience credit, reference forms, and application deadlines.
```

## AI Session Link
[Link to AI Chat](https://share.gemini.google/F0aKDScyiQb9)



## Week 4: Design & Layout.

- Primary - Deep Navy Blue #17365D
- Accent - Golden Amber #F2A93B
- Text - Soft Off-White #F7F9FC, or #000 for a light background 

- With my Project being related in a way to academics I wanted it to reflect that though its palet so I selected this palet as it instantly reminded me of the UC School system colors

- Headings: Georgia, "Times New Roman", serif

- Body Text: Arial, Helvetica, sans-serif

- I chose Georgia for my headings because it looks professional and is used as a backup font by the University of California.
- I chose Arial for my body text because it is simple and easy to read.
- The other two were common back-up fonts just to make sure its avaibale on most devices.

## Week 5: Accessibility & Layout

# Accessibility

- I changed my font from picels (px) to REM's (rem) because REMs adjust based on the user's browsers font size settings. This makes the website more accessible by allowing users to increase or decrease text size on their needs.


# Box Model

- I used padding: 30px; inside my .cta-box to create space between the text and the border, making the content easier to read. I used margin: 60px auto; to add space above and below the box while keeping it centered horizontally on the page.


## Week 7 Engineering Notes section to your README.md

- My descendant selector section.tip-card h2 has a specificity score of (0, 1, 2).
- The score comes from having zero IDs, one class, and two HTML elements.
- This selector has a higher specificity than my global h2 selector, which has a score of (0, 0, 1). This allows me to style the headings inside my study tip cards without affecting the headings on the other pages.

- I used background-size: cover to fill my hero section and background-position: center top to keep the upper portion of my image visible when resizing the browser.

 
## Week 8 Engineering Notes

# The Why Behind the Breakpoint

- I chose 1000px as my breakpoint after performing the Squish Test on my Resources page.
- At 768px and 900px, my text and image looked cramped when placed side by side. At 1000px, both columns had enough space to display comfortably.
- I tested at 999px and 1000px to verify that my grid switched between one and two columns correctly.

# Alignment logic

- I removed the default browser margins and padding from my navigation's ul using margin: 0; and padding: 0;.
- This removed unnecessary spacing and allowed me to use align-items: center; to vertically align my logo and navigation links.
- I used justify-content: space-between; to separate my logo and navigation and gap to control the spacing between links.

# Nesting Benefits

- Nesting my media queries inside their selectors keeps related CSS properties together.
- This makes my code easier to read, understand, and maintain instead of having separate media queries at the bottom of my stylesheet.
- I used nested media queries inside my .feature-grid, h1, and h2 selectors.


## Week 9 Sub Pages

# The why behind the topics

- My first subpage focuses on the FE Electrical and Computer Engineering exam, including the different exam topics and preparation strategies. I chose this topic because I have already passed my FE exam and wanted to expand on the information provided in my Study Tips page.
- My second subpage focuses on the three PE Electrical and Computer Engineering specializations: Power, Computer Engineering, and Electronics, Controls, and Communications. I chose this topic because I am interested in pursuing my PE license and learning about the different career paths available.
- The FE exam subpage is linked from my Study Tips page, and the PE specializations subpage is linked from my Resources page. This allows me to keep my original three navigation menu items while expanding the content of my website.