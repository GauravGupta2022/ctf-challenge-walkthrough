# Write-Up for CTF Challenge
## Context & Sourcing
- Challenge taken from UCLA's ACM Cyber Club
- Challenge name: misc/ehs-slop (written by Pierce)
- [Link to challenge](https://platform.acmcyber.com/challs)
## Challenge Description
- Jason could not believe what he saw on UCLA EHS's website -- AI slop! Can you figure out where and when the attached image was generated? (Image in repository)
- [Page Link](https://ehs.ucla.edu/special-event-permits)
- Flag format is `cyber{model_month_day_year}` where model is the AI model in all lowercase that generated the image and month, day, and year are all 2 digit numbers. 
- For example, if the image was generated with CyberAI in December 31st, 2025, then the flag would be `cyber{cyberai_12_31_25}`
- Hint: It's no longer on the website, but you can still find it elsewhere.
## My Solution
- First, starting with the hint that the AI-generate image is no longer on the website, my gut-instinct would be to look up the website link on the [Internet Archive Wayback Machine](https://archive.org/) to check if it got saved there. Indeed, if you use the "Web Sites" filter, you can see 9 total changes in 2026 for the EH&S website (highlighted with blue circles). 
<img height="400" alt="Internet_Archive_ss" src="https://github.com/user-attachments/assets/4c11d4ae-b0c4-4ff4-928d-a96f26b1192d" />

-  Starting in January, we can look through the saved instances of the website, and we'll see that the snapshots taken on [April 11th](https://web.archive.org/web/20260411213551/https://ehs.ucla.edu/special-event-permits) and [April 15th](https://web.archive.org/web/20260415093645/https://ehs.ucla.edu/special-event-permits) show the AI-generated image.
- <img height="400" alt="Screenshot 2026-12-06 at 8 27 47 PM" src="https://github.com/user-attachments/assets/62e349c6-4bab-4a41-981d-4198217b88a0" />

- 

