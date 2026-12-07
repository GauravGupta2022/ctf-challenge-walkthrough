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
- 