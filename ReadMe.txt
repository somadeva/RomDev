2026-12-02

The problem: the rule that turns aṃ into a bare ं was meant for the -aṃ after a consonant (kaṃ). In practice it applied whenever the character before it wasn't a vowel, and the start of a word counts as "not a vowel", so the अ of aṃsam was dropped. The rule for aḥ had no condition at all, so a word-initial aḥ lost its अ too.

The fix: both rules now apply only after a consonant. I tested it with XeLaTeX and Sanskrit 2003: aṃsam → अंसम्, aṃśaḥ → अंशः, aḥ → अः, while कंस, संयोगः and अहं are unchanged. I also typeset all 5,926 distinct words of the Śārīrasthāna files with the old and the new map. The only words that changed were the ones starting with aṃ (अंसौ, अंसयोर्, अंसफलके …).

Note: If you recompile the map yourself, teckit_compile needs the -u flag, or it rejects the UTF-8 source.

2014-07-26 added the following CC license, with explicit permission from Somdev Vasudeva:

  This work is licensed under the Creative Commons Attribution 4.0 International License. 
  To view a copy of this license, visit http://creativecommons.org/licenses/by/4.0/.

v0.3. An improved version of my earlier TECkit map to dynamically convert UTF8 Romanized Sanskrit and Prakrit to Devanagari in XeLaTeX. This version fixes:

—Roman capitals are converted.

—Prakrit medial Vowels are handled gracefully without the need for {} (except, of course, for ambiguous diphthongs such as ai vs. a{}i).

—Added a common quotemark U+2019 > avagraha.

—Better handling of conjuncts by avoiding unnecessary joiners (Thanks to J.D. Smith for this improvement which meant searchable DN!).
                         
—Support for Prakrit. You can use diaereses (gaa = gaä) and breves (only initial short e and o for now, e.g. ĕttha etc. ) and tildes to mark prosodically short nasalisations (e.g. tāĩ vs. tāiṃ or tāïṃ). 
                                                                                          
Outstanding is support for Vedic accents.
