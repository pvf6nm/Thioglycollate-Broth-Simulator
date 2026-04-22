 # Thioglycollate Broth Simulator

# Click Here: https://pvf6nm.github.io/Thioglycollate-Broth-Simulator/

**Course concept:** Oxygen requirements of bacteria — obligate aerobes, obligate anaerobes, facultative anaerobes, microaerophiles, and aerotolerant anaerobes

## What it teaches

Students memorize the five oxygen categories as a list, but the real intuition comes from *seeing* where each organism grows in a thioglycollate tube. The tube creates a natural O₂ gradient — high at the surface, zero at the bottom — and each organism grows in the band that matches its metabolism. The tool recreates that exact experiment interactively so students can test all five types in seconds instead of waiting days for a lab.

The underlying concept is that oxygen sensitivity tracks with which enzymes an organism has. Superoxide dismutase detoxifies superoxide, catalase breaks down hydrogen peroxide, and cytochromes enable aerobic respiration. Missing any of these constrains where the organism can live. The tool pairs each visual growth pattern with the enzyme set that explains it.

## How it works

The tube shows a realistic pink-to-clear color gradient matching how resazurin indicator actually behaves in thioglycollate — pink where oxidized (O₂ present), clear below. Oxygen drops exponentially with depth, which is how real tubes behave due to thioglycollate's reducing action.

Students click one of five organism buttons to inoculate a streak down the center of the tube. Each organism has a different growth curve across the O₂ gradient. Obligate aerobes and anaerobes also die outside their zone, so the streak thins out and the growth band emerges over ~30 seconds. The side panel updates with the metabolism and key enzymes for whichever organism was last inoculated.

The five patterns students can produce:

Obligate aerobes grow only at the surface. Microaerophiles grow in a thin band just below. Facultative anaerobes grow everywhere, densest at the top. Aerotolerant anaerobes grow evenly throughout. Obligate anaerobes grow only at the bottom. Matching these patterns is a common exam question and this tool builds that recognition directly.

## How AI was used

I used Claude as a design partner across the whole process. First for scoping — I described the teaching target and Claude helped narrow to the thioglycollate tube specifically because it's the canonical visualization students see in lecture and lab. Second for implementation — Claude wrote the HTML and JavaScript including the O₂ gradient physics, the growth curves for each organism, and the resazurin color transition. Third for iteration — I pushed back on an early version that had too many sliders and minor parameter knobs, and had Claude simplify down to the essential controls. Lastly, I used AI to help me edit this writeup.

The design decision AI did not make was choosing the five organism examples. I picked real organisms from lecture (Pseudomonas, H. pylori, E. coli, Strep, Clostridium) so the tool connects to pathogens students already know rather than abstract "Organism A vs Organism B."

## What I'd improve with more time

The biggest missing piece is temporal dynamics. Real thioglycollate tubes take 24–48 hours to show clear growth bands, and students could learn something from watching the gradient re-establish after shaking (which reintroduces O₂). Adding a "shake tube" button that temporarily floods the medium with O₂ would let students see obligate anaerobes die off dramatically and illustrate why anaerobic technique matters in the lab. I'd also add an overlay mode that lets students inoculate two organisms at once to compare growth bands side by side, which is closer to how the five-tube textbook figure is usually presented.
