# CGI Deck Builder

The CGI Deck Builder is a tool that, in tandem with CGI Assist, builds CGI-branded PowerPoint presentations in minutes. As a simple html file that can be run offline, users fill out information about their project by uploading files, providing text descriptions, and any other supplemental information. After a few minutes of entering information, you are given a prompt to give to CGI assist to build your PowerPoint. In the end, you are given a professional, CGI-branded presentation, adhering to professional standards and guidelines, with little to no remediation required once created.


## How it works

1. **Add your files.** Drop in up to three documents (.docx, .pdf, .pptx, .md or .txt) and say in a few lines what the project is about.
2. **Set the requirements.** Pick the audience, the goal, the number of slides and the story structure. The tool suggests a storyboard structure, and you can rename, move, add or remove planned slides.
3. **Send it to CGI Assist.** The page writes the prompt for you and packages the files to upload. You paste the prompt, CGI PowerPoint Template, and source files into CGI Assist. It replies with the slide content.
4. **Build the deck.** Paste the reply back into CGI Deck Builder. It checks the content, points out weak spots and offers fixes, then builds the PowerPoint from the official CGI template.

*The deck builder site does not use AI. The prompt is composed from a pre-written script in the html code, that is crafted to have placeholders your uploaded information, file names & content, parameters, and requirements. It takes your inputs and plugs them into the prompt script (think of it like a Madlib), CGI Assist then builds off of the prompt and returns a JSON output. That output is pasted back into CGI Deck Builder, that parses the JSON into a .pptx output, complete with CGI-branded styles, icons, fonts, and images.*

## Why use it

- **Saves time.** A first draft deck takes minutes instead of hours.
- **On brand every time.** Every deck uses CGI's own templates, colors and layouts. You don't have to fix fonts or line things up.
- **Better slides.** Each title states the point of its slide, each slide makes one point, and every slide has a visual. A label and a tracker at the top show where each slide sits in the story.
- **Notes you can present from.** The speaker notes follow the slide point by point, making it easy to follow along while presenting.
- **Catches mistakes.** CGI Deck Builder flags mismatch items in your description that aren't in your files, and before building it, it flags vague titles, thin notes and repeated points.
- **One prompt.** Everything is set up so a single prompt to CGI Assist is enough.


**Open it:** download `index.html` and double-click it. It runs in any browser, works offline, and needs no install.

