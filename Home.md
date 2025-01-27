# [Data Dictionary](Table-00-Data-Dictionary)
The following is a AI back translation of the data in the sotrage lay compiled by ChatGpt and manual efforts. It needs to be reviewed and updated for accuracy. 

# [Solution Architecture](Solution-Architecture)
   * [Overview](Solution-Architecture# overview)
   * [Functional Requirements](Solution-Architecture# functional-requirements)
   * [Non Functional Requirements](Solution-Architecture# non-functional-requirements)
   * [User Stories](Solution-Architecture# user-stories)
   * [User Description](Solution-Architecture# user-description)
   * [C1 Context Diagram](Solution-Architecture# c1-context-diagram)
- [Appendix ](Solution-Architecture# appendix)
   * [Book Summary](Solution-Architecture# book-summary)
   * [Book Analysis for technical content](Solution-Architecture# book-analysis-for-technical-content)

# Data Dictionary
The following is a AI back translation of the data in the sotrage lay compiled by ChatGpt and manual efforts. It needs to be reviewed and updated for accuracy. 

## **Quran Data**
  - [**Table buckwalter-encoding**](Table-Buckwalter-Encoding) - The buckwalter-encoding table serves as a reference for transliterating Arabic text into Latin characters using the Buckwalter system. This standardized mapping is widely used in computational linguistic studies and text processing of Arabic.
  - [**Table dictionary-entries**](Table-Dictionary-Entries) - The dictionary-entries table acts as a lexicon for the Qur'an, cataloging definitions, transliterations, and related forms of words. It is a foundational resource for both linguistic analysis and translation work.
  - [**Table exact-arabic-list**](Table-Exact-Arabic-List) - The exact-arabic-list table provides a precise list of Arabic words in their original script, extracted from the Qur'an. It is used to ensure textual accuracy and facilitate analyses requiring direct access to the Qur'an's language.
  - [**Table exact-transliteration-list**](Table-Exact-Transliteration-List) - The exact-transliteration-list table contains transliterated versions of Arabic words from the Qur'an, using standardized Latin scripts. This is especially useful for linguistic studies and for readers unfamiliar with the Arabic script who wish to study the Qur'an's phonetics and structure.
  - [**Table formula-archetype-list-lower**](Table-Formula-Archetype-List-Lower) - The formula-archetype-list-lower table organizes formulaic expressions by their archetypal forms, categorizing repeated patterns into simplified or "lower-case" structures for linguistic generalization. It is instrumental in recognizing underlying archetypes in the Qur'an's repetitive stylistic elements.
  - [**Table formula-id-codes-linked-global-words**](Table-Formula-Id-Codes-Linked-Global-Words) - The formulaic-glosses table provides glosses or meanings for recurring formulae in the Qur'an, adding semantic context to repeated phrases. It helps in understanding the significance and meaning behind formulaic elements in the Qur'an's structure.
  - [**Table formula-list**](Table-Formula-List) - This table maps formulaic phrases to their unique identifiers, linking them to globally occurring words within the Qur'an. It serves as a bridge between formulaic data and individual lexical items, aiding in understanding the compositional use of words across formulaic expressions.
  - [**Table formulaic-glosses**](Table-Formulaic-Glosses) - The formula-list table contains a comprehensive catalog of repeated phrases or formulae in the Qur'an. It captures patterns of words or phrases that recur throughout the text and provides details on their frequency, position, and context. This table is essential for identifying formulaic structures used in linguistic, thematic, and rhetorical analyses of the Qur'an.
  - [**Table intertextual links**](Table-Intertextual-Links) - The intertextual links table documents references and connections between Qur'anic verses and external texts or traditions. It includes source details, bibliographic references, and text comparisons, supporting studies on the Qur'an's historical and literary context.
  - [**Table intertextual sources**](Table-Intertextual-Sources) - The intertextual sources table documents connections between Qur'anic verses and external texts, providing bibliographic references and source language data. This table supports comparative studies, highlighting the intertextuality of the Qur'an with earlier scriptures and traditions.
  - [**Table lemma-list**](Table-Lemma-List) - The lemma-list table contains base forms of words 
  - [**Table proper-noun-list**](Table-Proper-Noun-List) - The proper-noun-list table catalogs proper nouns found in the Qur'an, along with their transliterations, alternative spellings, and associated Arabic script. This dataset is instrumental in identifying and analyzing references to key individuals, places, and entities within the text, providing a foundation for historical and thematic studies.
  - [**Table quran-data**](Table-Quran-Data) - This table represents the foundational dataset for the Qur'an, including information about its words, verses, chapters 
  - [**Table quran-full-parse**](Table-Quran-Full-Parse) - This is a denormalise view and combines a number of tables into a single fast moving table. This table provides a detailed grammatical breakdown of each verse, including word-by-word parsing and annotations of parts of speech. It is an essential resource for linguistic and syntactic analysis of the Qur'an.
  - [**Table quran-translation**](Table-Quran-Translation) - This table contains multiple translations of the Qur'an into various languages, each entry aligning with its corresponding verse. It includes details like the translator’s name and translation metadata, making it a valuable resource for comparative studies and linguistic research.
  - [**Table quran-verse-endings**](Table-Quran-Verse-Endings) - This table focuses on the rhyming and stylistic structures at the end of Qur'anic verses. It documents verse-ending patterns, including linguistic and phonetic features, and is vital for studying Qur'anic rhyme and rhythm.
  - [**Table render-formulaic-density-summaries**](Table-Render-Formulaic-Density-Summaries) - This table summarizes data on formulaic density within the Qur'an, categorizing it by root structures and lemmas. It supports linguistic studies on the prevalence and distribution of formulaic language across chapters and contexts.
  - [**Table root-list**](Table-Root-List) - The root-list table organizes words in the Qur'an by their linguistic roots, which form the basis of the Arabic language. It includes metadata such as occurrences and derivations, aiding in morphological and etymological studies.
  - [**Table stats-suras**](Table-Stats-Suras) - This table provides statistical data on each sura, including verse and word counts, provenance 
  - [**Table sura-data**](Table-Sura-Data) - This table provides metadata about each sura 
  - [**Table translation-list**](Table-Translation-List) - The translation-list table catalogs translations of the Qur'an, detailing the translator, publication date, and descriptive notes. It allows users to explore and compare different interpretive perspectives on the text.
  - [**Table transliteration-exceptions**](Table-Transliteration-Exceptions) - The transliteration-exceptions table defines exceptions in standard transliteration rules, capturing unique cases where a word is rendered differently for linguistic or contextual reasons. It ensures consistency and accuracy in transliteration output.
  - [**Table usage-verses-searches**](Table-Usage-Verses-Searches) - This table logs searches performed by users for specific verses or queries, capturing metadata like referring pages and timestamps. It provides an audit trail of search behavior, useful for understanding user needs and refining search algorithms.

## **Application Specific Tables**
  - [**Table failed-searches**](Table-Failed-Searches) - The failed-searches table logs unsuccessful user search queries, capturing details like the timestamp and user ID. This data helps in improving the search functionality by identifying gaps or user challenges in retrieving relevant results.
  - [**Table help-page-links**](Table-Help-Page-Links) - This table contains metadata about help pages, including titles and URLs, allowing for easy navigation and access to user guides. It serves as a resource for assisting users in understanding system functionalities and features.
  - [**Table login-logs**](Table-Login-Logs) - The login-logs table records user login activity, including timestamps, IP addresses, and user information. This data is vital for security audits and tracking user access patterns.
  - [**Table quick-tips**](Table-Quick-Tips) - The quick-tips table provides a collection of short, actionable suggestions for users navigating the system. It offers guidance on common tasks like searching verses, analyzing roots, and using advanced search functions.
  - [**Table tooltip-text**](Table-Tooltip-Text) - This table contains text for tooltips displayed in the system, providing concise explanations of features or data points. It enhances the user interface by offering quick and context-sensitive help.
  - [**Table usage**](Table-Usage) - The usage table tracks user activity, including the pages they load, timestamps, and associated metadata. It provides insights into user behavior and system utilization, aiding in feature optimization and user experience improvements.
  - [**Table users**](Table-Users) - The users table stores user account details, including login credentials, preferences, and activity data. It is a core component of user management, supporting authentication and personalization features.

## **Application Specific Tables with no table examples [Todo]**
  - [**Table bookmarks**](Table-Bookmarks) - This table allows users to save and manage bookmarks for specific verses or sections of the Qur'an, including timestamped metadata. It is a useful feature for revisiting and studying key passages.
  - [**Table history**](Table-History) - The history table records user activity history, such as recently viewed verses or pages. It provides a convenient way for users to revisit previously accessed content.
  - [**Table messages**](Table-Messages) - This table records system-generated messages sent to users, including their content, expiration dates, and status 
  - [**Table tagged-verses**](Table-Tagged-Verses) - The tagged-verses table tracks associations between user-defined tags and specific Qur'anic verses. It supports custom annotations and thematic exploration of the text.
  - [**Table tags**](Table-Tags) - The tags table enables users to categorize and label verses or content, storing tag names, colors, and related metadata. This functionality facilitates personalized organization and retrieval of content.

# Code Description

## Administration
 - [app/admin/customer_statistics.php](Arabic-Letters-Transliterations-And-Encodings) - The page provides a dashboard for administrators to analyze customer activity and statistics.
 - [app/admin/failed_searches.php](Auth) - The PHP file displays a list of failed search records along with various user information.
 - [app/admin/lemmata_correction_tool.php](Auth-Functions) - The PHP page is a lemma correction tool used to review and edit lemma translations in a database. It allows users to filter, search, and make changes to lemma entries, including correcting translations, adding alternative translations, and marking them as fixed.
 - [app/admin/login_logs.php](Average-Word-Length-Per-Sura-Chart) - The PHP file is a page that displays a list of user login records along with additional information such as user name, IP address, and administrator status. It also provides options to view the data in chart form.
 - [app/admin/page_usage_statistics.php](Back-To-Top-Button) - The PHP file generates a page usage statistics report. It includes the following features:
 - [app/admin/parsing_tagger.php](Bookmark-Manager) - The parsing tagger tool is designed to facilitate the creation and management of parsing data for the Quran. It allows users to easily tag suras and perform various operations related to parsing.
 - [app/admin/translation_word_tag_stats.php](Bookmarks) - The PHP file generates a report on translation tagging statistics for each translation in the Quran database.
 - [app/admin/user_detail.php](Bookmarks-Manager) - The PHP file displays the content of a user detail page. It includes tabs for displaying bookmarks and tags created by the user.
 - [app/admin/user_management.php](Browse-Root-Usage) - The PHP file is to provide a user management system that allows administrators to view, edit, and delete user accounts.
 - [app/admin/verse_search_logs.php](Browse-Sura) - The PHP file is a web page that displays a table of log entries related to verses and searches. The page allows users to filter and navigate the logs based on various criteria.
 - [app/admin/word_correction_logs.php](Browse-Intertextual-Connections) - The PHP file displays a list of word corrections made in a database. The script allows users to filter the list by different criteria, such as the status of the corrections (not yet approved, approved but not applied, or applied) and search for specific words.
 - [app/admin/word_correction_tool.php](Browsing-The-Sura-List) - The PHP file is to improve the accuracy and quality of Quranic translations by allowing users to report and correct errors.
 - [app/ajax/ajax_pdf_load.php](Chart-Intertextual-Connections) - The PHP file displays a PDF page from a specific resource, along with navigation controls for paging through the pages.

## Authentication

### **Is Not Imported**
 - [app/auth/login.php](php-description-059) - The PHP file is the PHP file for a login page in a Qur'an Tools application. It handles user authentication and provides various functionalities based on the session variables set in the `/auth/auth.php` file.
 - [app/auth/logout.php](php-description-060) - The PHP file handles the user logout process for the Qur'an Tools website.
 - [app/auth/password_reset.php](php-description-061) - The PHP file handles the password reset process for a website. It allows users to reset their passwords by entering a valid reset code.
 - [app/auth/register.php](php-description-062) - The PHP file is for a web page that allows users to register for a new account.
 - [app/auth/request_password_reset.php](php-description-063) - The code is a PHP file allows users to request a password reset for their account.

### **Is Imported**
 - [app/auth/auth.php](php-description-057) - **IsImported** The PHP file is designed to ensure that users are logged in before they can access certain pages on a website. It performs the following steps:
 - [app/auth/auth_functions.php](php-description-058) - **IsImported** The PHP file implements a user authentication and authorization system using PHP sessions and cookies. It includes functions for logging in, logging out, and handling user authentication.

## Content Browsing

 - [app/verse_browser.php](php-description-024) - The verse browser displays the results of a search query, allowing users to navigate and view individual verses.
 - [app/ajax/ajax_intertextuality_list.php](php-description-045) - The PHP file generates an HTML page that displays a list of intertextual connections for a given reference.
 - [app/ajax/ajax_loupe_verse_viewer.php](php-description-047) - The PHP file is a JavaScript and PHP file is used to highlight Arabic words in a Quranic text based on user preferences.
 - [app/intertextuality/intertextual_viewer.php](php-description-171) - The PHP file is a web page that displays information about a source and its intertextual links.

## Core Functionality

 - [php_base_page.php](php-description-002) - The purpose of The PHP file is to provide a template for web pages that require user authentication and have a standard structure. It includes all the necessary components for a basic website layout.
 - [app/examine_root.php](php-description-012) - The PHP file generates a detailed page for examining the occurrences of a root word in the Quran.
 - [app/exhaustive_root_references.php](php-description-013) - The PHP file generates a list of references to root or lemma occurrences in the Quran.
 - [app/home.php](php-description-014) - The PHP file describes the user interface of a web application or website. It includes various sections and components such as:
 - [app/index.php](php-description-015) - The PHP file is the starting point for a user authentication system. It handles the following tasks:
 - [app/maintenance.php](php-description-016) - The PHP file displays a maintenance page for a web application called Qur'an Tools (QT).
 - [app/preferences.php](php-description-017) - The PHP file appears to be a PHP file displays a user interface for managing user preferences in an application.

## Data Analysis

 - [app/selection_analyse.php](php-description-019) - The PHP file generates a table displaying root statistics for a given range of verses.
 - [app/selection_counts.php](php-description-020) - The PHP file displays a table and chart based on the selection of a single letter or all letters in the Quran. The table shows the occurrences of each letter in Meccan and Medina suras, along with the grand total. The chart visualizes the distribution of letter occurrences.
 - [app/selection_lengths.php](php-description-021) - The PHP file displays a web page that presents data on the lengths of suras in the Quran. It allows users to filter the results based on various criteria, such as the number of verses, words, mean verse length, and provenance (Meccan or Medina).
 - [app/word_associations.php](php-description-025) - The PHP file is a web page that displays the results of a word association analysis. It allows users to explore the co-occurrence of words with a given root word.
 - [app/zeitgeist.php](php-description-026) - The PHP file displays a table and chart of Sura browsing statistics. The table shows the number of times each Sura has been browsed or accessed, while the chart visualizes The data as a column graph.
 - [app/ajax/ajax_instant_parse.php](php-description-044) - The PHP file is part of a PHP file generates a tooltip for a word in a verse browser application. It is responsible for displaying information about the word, including its Arabic rendering, transliteration, gloss, parsing information, and search links.
 - [app/counts/count_all_lemmata.php](php-description-092) - The PHP file generates a table of lemmata (words) along with their associated statistics. The script includes features such as:
 - [app/counts/count_all_roots.php](php-description-093) - The PHP file generates a table of root information. It includes the following functionalities:
 - [app/counts/count_loanwords.php](php-description-094) - The PHP file generates an HTML page that displays a list of loanwords (words borrowed from other languages) in a Bible translation.
 - [app/counts/count_nouns.php](php-description-095) - The PHP file generates a HTML table displaying data related to noun occurrences in the Quran. The table includes the following columns:
 - [app/counts/count_proper_nouns.php](php-description-096) - The PHP file is a script that generates a web page displaying a list of proper nouns with their translations, glosses, and usage statistics. It includes features such as pagination, search functionality, and charts.
 - [app/counts/count_root_position.php](php-description-097) - The PHP file displays a table of root positions and their statistics, along with a page navigator.
 - [app/counts/count_verbs.php](php-description-098) - The PHP file generates a table displaying information about verbs and their associated root words.
 - [app/formulae/formulaic_density_by_sura.php](php-description-104) - The PHP file generates a report on the formulaic density of verses in the Quran.
 - [app/formulae/formulaic_density_by_verse.php](php-description-105) - The PHP file generates an HTML table displaying formulaic density by verse for a given set of parameters.
 - [app/formulae/formulaic_density_summary_table.php](php-description-106) - The page displays the average formulaic density for each sura and provenance (Meccan and Medina). The formulaic density is calculated as the total number of formulas in a sura divided by the total number of words in the sura.
 - [app/formulae/list_formulae.php](php-description-107) - The PHP file displays a table of formulae based on the search criteria. The script includes features such as pagination, data filtering, and chart generation.
 - [app/formulae/selection_formulae_analyse.php](php-description-108) - The PHP file provides a page that allows users to search for verses containing specific formulae. It features the following functionalities:
 - [app/formulae/sura_formulae_analyse.php](php-description-109) - The PHP file generates a table that displays information about formulae in the Quran, based on the input. The script takes various parameters, including the sura number, formula criteria, and an indicator for whether to show formulae in common between two suras.
 - [app/rhyme/rhyme_counts_per_sura.php](php-description-203) - The PHP file generates a table displaying the number of different verse ending (rhyme) patterns per sura in the Quran.

## Data Export

 - [app/formulae/export_full_gloss_list.php](php-description-103) - The PHP file is designed to generate SQL statements for updating the `FORMULA FULL GLOSS` column in the `FORMULA-LIST` table. The script extracts distinct formulas and their full gloss definitions from the table and creates SQL statements to update the `FORMULA FULL GLOSS` column with the corresponding values.

## Data Management

 - [app/browse_root_usage.php](php-description-006) - The PHP file generates an HTML table that displays statistics related to the use of root words in the Quran. The table includes data for all suras, as well as for suras categorized as Meccan or Medinan. The table also shows the number of unique root words used, the percentage of unique root words, and the number of hapax root words (root words used only once).
 - [app/browse_sura.php](php-description-007) - The PHP file generates a table of data on the number of suras, verses, words, formulae, and their distribution between Mecca and Medina.
 - [app/database_error.php](php-description-009) - The PHP file is a database error page for a website called Qur&rsquo;an Tools. It displays an error message and provides contact information for the support team.
 - [app/dictionary.php](php-description-010) - The HTML page displays the search results for a dictionary query. It includes the following features:
 - [app/verse_browser.php](php-description-024) - The verse browser displays the results of a search query, allowing users to navigate and view individual verses.
 - [app/ajax/ajax_buckwalter_list.php](php-description-039) - The PHP file powers the Extra Characters List Pop Up on the home page. It displays a table containing Arabic glyphs, their Buckwalter Encoding (a phonetic representation of Arabic letters), and descriptions.
 - [app/ajax/ajax_instant_list_formulae.php](php-description-043) - The PHP file you have is designed to power a Instant Details Formulae Lister. It retrieves and displays a list of formulae based on user-specified criteria.
 - [app/ajax/ajax_lemma_edit_save.php](php-description-046) - The PHP file provides a mechanism for administrators to update the corrected transliteration, alternative transliteration, and lemma fix status for entries in a "LEMMA-LIST" table.
 - [app/formulae/edit_formula_full_gloss.php](php-description-102) - The PHP file is a web page that allows administrators to edit the full gloss of a formula in a database.
 - [app/intertextuality/intertextual_browser.php](php-description-170) - The PHP file implements a page navigation system and data display for an intertextual browser. Let's break down the functionality:

## Data Visualization

 - [app/ajax/ajax_individual_letter_chart.php](php-description-042) - The primary PHP file is to:
 - [app/charts/chart_average_word_length.php](php-description-064) - The chart displays the average word length for each sura in the Quran.
 - [app/charts/chart_formulae_in_common_by_sura.php](php-description-065) - The text describes a web page that displays a chart showing the common formulas between a specific sura and other suras in the Quran. The chart includes options to filter the results by formula length, type, provenance, and sorting order.
 - [app/charts/chart_formulae_unique_to_sura.php](php-description-066) - The PHP file describes a web page that displays a chart showing the number of unique formulae used in each sura of the Quran.
 - [app/charts/chart_formulae_used_per_sura.php](php-description-067) - The PHP file is a template for an interactive web page that displays a chart showing the number of formulae used in each sura of the Quran.
 - [app/charts/chart_formulaic_density.php](php-description-068) - The chart presents the formulaic density of each sura in the Quran, based on a specified formula type and provenance. Formulaic density is the number of formulas per 100 words in a sura.
 - [app/charts/chart_formulaic_density_by_verse.php](php-description-069) - The chart presents the formulaic density of each verse in a given Quranic surah. Formulaic density is the percentage of words in a verse that are part of formulas.
 - [app/charts/chart_formulaic_diversity_per_sura.php](php-description-070) - The PHP file generates a chart displaying the formulaic diversity of surahs in the Quran.
 - [app/charts/chart_formula_distribution.php](php-description-071) - The PHP file generates a chart that displays the distribution of formulae involving a specific root across different Surahs in the Quran.
 - [app/charts/chart_grammatical.php](php-description-072) - The PHP file is to provide a user-friendly interface for visualizing grammatical data in a manner that allows users to filter and sort the data based on their needs.
 - [app/charts/chart_intertextual_connections.php](php-description-073) - The chart titled "Chart of Verses with Intertextual Connections per Sura" visualizes the number of verses in each sura of the Quran that contain intertextual connections.
 - [app/charts/chart_intertextual_links_per_source.php](php-description-074) - The PHP file creates a FusionCharts chart that displays the number of intertextual links per source.
 - [app/charts/chart_lemmata.php](php-description-075) - The PHP file generates a chart displaying the occurrences of a specific lemma across different Surahs in an Islamic corpus.
 - [app/charts/chart_length_characteristics.php](php-description-076) - The PHP file generates a line chart that displays the percentage of verses in a specific sura of the Quran with different lengths.
 - [app/charts/chart_loanwords_per_sura.php](php-description-077) - The PHP file generates a chart depicting the distribution of foreign vocabulary in the Quran.
 - [app/charts/chart_nouns.php](php-description-078) - The PHP file displays a chart of noun occurrences based on a specific root. It provides options to filter the data by provenance (Meccan, Medinan, or All Suras), count type (All Occurrences or Occurrences per 100 Words), and sort order.
 - [app/charts/chart_rhyme_homogeneity.php](php-description-079) - The PHP file generates a FusionCharts chart that visualizes the rhyme/verse ending homogeneity per sura in the Quran.
 - [app/charts/chart_rhyme_number_of_patterns.php](php-description-080) - The chart displays the number of different verse ending patterns (rhymes) in each sura of the Quran.
 - [app/charts/chart_rhyme_verse_endings.php](php-description-081) - The PHP file generates a chart displaying the frequency of verse endings (rhymes) in the Quran.
 - [app/charts/chart_roots.php](php-description-082) - The PHP file generates a web page for displaying a chart of root occurrences in the Quran.
 - [app/charts/chart_root_usage.php](php-description-083) - The code is a PHP file generates a chart displaying root usage in the Quran. It allows users to filter the data by provenance (Meccan, Medinan, all suras), count type (all occurrences, occurrences per 100 words), and sort order.
 - [app/charts/chart_sura_length.php](php-description-084) - The chart visualizes the lengths of surahs in the Quran, categorized by their provenance (Meccan or Median).
 - [app/charts/chart_tags.php](php-description-085) - The PHP file generates a column chart in FusionCharts that displays the number of verses tagged with each tag for a specific user.
 - [app/charts/chart_user_logins_by_month.php](php-description-086) - The PHP file generates a chart of monthly logins for a specific user.
 - [app/charts/chart_user_login_ips.php](php-description-087) - The PHP file generates a FusionCharts pie chart that displays the distribution of login IP addresses for a specific user.
 - [app/charts/chart_user_searches_by_month.php](php-description-088) - The PHP file generates a chart that displays the monthly or daily search/verse lookup activity for a specific user.
 - [app/charts/chart_verbs.php](php-description-089) - The PHP file generates a bar chart using the FusionCharts JavaScript library to display the occurrences of a specific verb in the Quran.
 - [app/charts/chart_verse_lengths.php](php-description-090) - The PHP file generates a chart of verse lengths for a specific sura in the Quran. It uses the FusionCharts library to create a column chart that displays the number of words in each verse.
 - [app/charts/provenance_footer.php](php-description-091) - The PHP file is responsible for generating a legend that indicates the origin of sura data in a provenance diagram.

## Error Handling

 - [app/404.php](php-description-003) - The is a PHP file for a customized 404 error page for a Qur'an Tools website.
 - [app/config_error.php](php-description-008) - The PHP file is the structure of a custom 404 error page for a Qur&rsquo;an Tools website.
 - [app/database_error.php](php-description-009) - The PHP file is a database error page for a website called Qur&rsquo;an Tools. It displays an error message and provides contact information for the support team.

## Informational Pages

 - [app/about.php](php-description-004) - The PHP file is to provide users with information about the Qur'an Tools project, its methodology, and its data sources.
 - [app/ajax/ajax_home_page_commands_help_tips.php](php-description-041)

## Legal

 - [app/licenses/license.php](php-description-201)
 - [app/licenses/terms.php](php-description-202) - The PHP file is a Terms of Use page for a web application called "Qur'an Tools" (QT).

## Library
### **Is Not Imported**
 - [app/library/admin/customer_statistics.php](php-description-197) - To provide a mechanism for retrieving customer activity and login statistics over different time periods.
 - [app/library/back_to_top_button.php](php-description-173) - The PHP function and file aim to implement a "back to top" button on a webpage.
 - [app/library/menu_minimum.php](php-description-186) - **Menu Structure**
 - [app/library/messages.php](php-description-187) - The PHP file is a module that allows the insertion of messages for individual users or groups of users on the home page.
 - [app/library/print_control.php](php-description-188) - I understand that The PHP file contains HTML and JavaScript code. However, I am unable to access the specific context of the code, such as the purpose of the webpage or the functionality of the JavaScript code. To provide a helpful response, I would need more information about the code and its intended use.
 - [app/library/sura_picker.php](php-description-192) - The PHP file generates a HTML table that displays a list of 114 sura numbers. Each sura number is a clickable element that triggers a JavaScript function called `click_sura_number()` when clicked.
 - [app/library/database/login_logs_functions.php](php-description-199) - Functions for Database Calls to the LOGIN-LOGS Table
 
### Is Imported
 - [app/library/flash.php](php-description-177) - **IsImported** The PHP file is responsible for displaying flash messages on a web page. Flash messages are used to communicate temporary notifications or alerts to users.
 - [app/library/standard_header.php](php-description-191) - **IsImported** The PHP file defines the HTML elements that should be included in the `<head>` section of most pages on a website.
 - [app/library/gtm_body.php](php-description-181) - **IsImported** The PHP file is a PHP conditional statement that checks if the user is logged in and then includes Google Tag Manager (GTM) code if they are. Here's a breakdown of the code:
 - [app/library/arabic.php](php-description-172) - **IsImported** The PHP file defines a dictionary named `arabic_glyphs` containing information about Arabic glyphs, including their corresponding Unicode code points and orthographies. Each key in the dictionary represents an Arabic glyph, and the corresponding value is a dictionary containing the glyph's information.
 - [app/library/colours.php](php-description-174) - **IsImported** The PHP file defines an array of 60 colours. Each colour is represented as a hexadecimal string. The array is stored in the variable `$colourArray`.
 - [app/library/config.php](php-description-175) - **IsImported** The PHP file is a configuration file for a web application called QT. It defines various constants and settings that are used throughout the application.
 - [app/library/database.php](php-description-176) - **IsImported** The PHP file contains a collection of commonly used functions for database operations, such as connecting to the database, querying the database, and escaping values.
 - [app/library/flash_functions.php](php-description-178) - **IsImported** The PHP file defines a set of functions for managing flash messages in a session. Flash messages are temporary messages that are displayed to the user and then automatically disappear.
 - [app/library/footer.php](php-description-179) - **IsImported** The PHP file generates the footer section of a website or web application. It includes the following elements:
 - [app/library/functions.php](php-description-180) - **IsImported** The code contains a collection of functions and utility methods that are used throughout the application. They perform various tasks such as:
 - [app/library/gtm_head.php](php-description-182) - **IsImported** The PHP file is used to conditionally include Google Tag Manager (GTM) code in a web page based on the user's login status.
 - [app/library/hash.php](php-description-183) - **IsImported** The PHP file implements a PHP function called `hash_password()` for password hashing and a function called `match_hash()` that simply echoes a message.
 - [app/library/mail_functions.php](php-description-184) - **IsImported** The PHP file is a collection of functions for sending emails within the Qur'an Tools (QT) application. These functions are responsible for password resets, error notifications, and general messages to the QT admin.
 - [app/library/menu.php](php-description-185) - **IsImported** 
 - [app/library/quick_tips.php](php-description-189)
 - [app/library/search_engine.php](php-description-190) - **IsImported** The PHP file is a PHP function named `search_translations()` that performs a search operation on a database of translations.
 - [app/library/transliterate.php](php-description-193) - **IsImported** The PHP file is a PHP function that performs Arabic to English transliteration. It converts Arabic characters into their corresponding English equivalents.
 - [app/library/verse_parse.php](php-description-194) - **IsImported** The PHP file is part of a function that parses and validates a reference to a range of verses in a Bible passage. The function takes a reference string as input and performs the following tasks:
 - [app/library/verse_renderer.php](php-description-195) - **IsImported** The PHP file appears to be part of a PHP file displays the translation and parsing information for verses in the Quran. It retrieves data from various tables in a database, including the `QURAN-DATA`, `TRANSLATION-LIST`, and `TAGS` tables.
 - [app/library/verse_simplifier.php](php-description-196) - **IsImported** The `verse_list_simplify()` function simplifies a list of verses found by a search or lookup operation. It aims to present the results in a concise and organized manner.
 - [app/library/admin/statistics.php](php-description-198) - **IsImported** The `Statistics` abstract class provides a framework for generating statistical reports. It defines common properties and methods used by concrete statistics classes, such as `CustomerStatistics` and `UserStatistics`.
 - [app/library/database/user_functions.php](php-description-200) - **IsImported** The PHP file provides a collection of functions for managing user data in a database. The functions allow users to create, update, and retrieve user information, as well as handle login attempts and account locking.

## Reference

 - [app/dictionary/jeffery.php](php-description-099) - The code is a PHP file displays a PDF dictionary of the Qur'an by Arthur Jeffery. It allows users to navigate through the dictionary pages using the arrow keys or by clicking on page numbers.
 - [app/dictionary/lane.php](php-description-100) - The code appears to be part of a web application that displays a PDF dictionary. It handles user input through arrow keys and provides an option to open the PDF in a new window.
 - [app/dictionary/penrice.php](php-description-101) - The PHP file displays a PDF dictionary page for the Penrice lexicon. It allows users to navigate through the pages using the arrow keys, escape key, and a page navigation function.

## User Interaction

 - [app/bookmark_manager.php](php-description-005) - The PHP file displays a list of bookmarks for a user and allows them to rename or delete them.
 - [app/easy_search.php](php-description-011) - The PHP file presents a Qur'an search tool that allows users to search for verses based on different criteria.
 - [app/search_hits.php](php-description-018) - The PHP file generates an HTML page with tables and charts displaying search results related to occurrences of certain words or phrases in the Quran.
 - [app/tag_manager.php](php-description-022) - The PHP file displays a list of tags and their associated verses for a user. It also provides options to create new tags, edit existing tags, and delete tags.
 - [app/ajax/ajax_clear_flash.php](php-description-040) - I understand that you require assistance with clearing the user's flash data in a PHP application. Here's how I can help:
 - [app/ajax/ajax_home_page_commands_help_tips.php](php-description-041)
 - [app/ajax/ajax_populate_home_page_root_list.php](php-description-049) - The PHP file is responsible for generating a list of roots displayed on the home page of a website. The list is populated via an AJAX call to improve page load speed and prevent flickering.
 - [app/ajax/ajax_populate_search_toolbar.php](php-description-050) - The PHP file is designed to populate a searchbar dropdown with suggestions for users based on their search history, bookmarks, and tags.
 - [app/ajax/ajax_quick_tips.php](php-description-051) - The PHP file handles AJAX requests related to quick tips in a web application. It receives POST requests with an action parameter and performs specific actions based on the request.
 - [app/ajax/ajax_tag_hover.php](php-description-052) - The PHP file is to provide a user interface for managing tags on verses. It allows users to quickly find verses with specific tags or remove tags from verses.
 - [app/ajax/ajax_tag_remove.php](php-description-053) - The PHP file is to allow users to remove tags they have applied to verses.
 - [app/ajax/ajax_tag_save_changes.php](php-description-054) - The script allows users to dynamically add or remove tags to individual verses in the Quranic application. It is part of a larger functionality that enables users to annotate and categorize verses based on their personal interpretations and preferences.
 - [app/ajax/ajax_tag_toolbox.php](php-description-055) - The PHP file allows users to apply tags to a specific verse.
 - [app/ajax/ajax_update_preferences.php](php-description-056) - The PHP file is designed to handle user preference changes for a web application. It receives user input via POST request and updates the corresponding preferences in the database.

## Help

 - [app/help/advanced-searching.php](php-description-110)
 - [app/help/analyse-root-position.php](php-description-112)
 - [app/help/analysing-verses-and-search-results.php](php-description-113)
 - [app/help/an-oral-formulaic-study-of-the-quran.php](php-description-111)
 - [app/help/arabic-letters-transliterations-and-encodings.php](php-description-114)
 - [app/help/average-word-length-per-sura-chart.php](php-description-115)
 - [app/help/bookmarks.php](php-description-117)
 - [app/help/bookmarks-manager.php](php-description-116)
 - [app/help/browse-intertextual-connections.php](php-description-118)
 - [app/help/browsing-the-sura-list.php](php-description-119)
 - [app/help/chart-of-intertextual-links-per-source.php](php-description-120)
 - [app/help/chart-of-verses-with-intertextual-connections.php](php-description-121)
 - [app/help/cross-referencing-formulas-in-a-selection-of-verses.php](php-description-122)
 - [app/help/examine-root.php](php-description-123)
 - [app/help/exhaustive-list-of-references-for-root-or-lemma.php](php-description-124)
 - [app/help/foreign-words-vocabulary-per-sura-chart.php](php-description-125)
 - [app/help/formulae-in-common-chart.php](php-description-126)
 - [app/help/formulaic-analysis.php](php-description-127)
 - [app/help/formulaic-commonalities-between-suras.php](php-description-128)
 - [app/help/formulaic-density-and-usage-statistics-per-sura.php](php-description-129)
 - [app/help/formulaic-density-by-sura-chart.php](php-description-130)
 - [app/help/formulaic-density-by-verse.php](php-description-131)
 - [app/help/formulaic-density-summaries.php](php-description-132)
 - [app/help/formulaic-diversity-per-sura-chart.php](php-description-133)
 - [app/help/grammatical-features-by-sura-chart.php](php-description-134)
 - [app/help/help-index.php](php-description-135)
 - [app/help/home-page.php](php-description-136)
 - [app/help/interlinear-mode.php](php-description-137)
 - [app/help/intertextual-connections-between-the-qur-an-and-other-texts-traditions.php](php-description-138)
 - [app/help/list-all-foreign-words.php](php-description-139)
 - [app/help/list-all-formulae.php](php-description-140)
 - [app/help/list-all-verbs.php](php-description-141)
 - [app/help/listing-and-cross-referencing-formulae-in-suras.php](php-description-142)
 - [app/help/looking-up-a-passage.php](php-description-143)
 - [app/help/menu-bar.php](php-description-144)
 - [app/help/number-of-different-verse-ending-rhyme-patterns-per-sura.php](php-description-145)
 - [app/help/number-of-different-verse-endings-rhymes-per-sura.php](php-description-146)
 - [app/help/number-of-formulae-used-per-sura-chart.php](php-description-147)
 - [app/help/performing-a-basic-search.php](php-description-148)
 - [app/help/preferences.php](php-description-149)
 - [app/help/root-usage-by-sura.php](php-description-150)
 - [app/help/sura-length-by-mean-verse-length.php](php-description-151)
 - [app/help/sura-length-by-words-chart.php](php-description-152)
 - [app/help/sura-length-chart.php](php-description-153)
 - [app/help/sura-rhyme-analysis.php](php-description-154)
 - [app/help/sura-verse-length-characteristics-chart.php](php-description-155)
 - [app/help/tags.php](php-description-156)
 - [app/help/template.php](php-description-157)
 - [app/help/the-dictionary-tool.php](php-description-158)
 - [app/help/the-easy-search-tool.php](php-description-159)
 - [app/help/the-foreign-vocabulary-of-the-qur-an.php](php-description-160)
 - [app/help/the-verse-browser-in-detail.php](php-description-161)
 - [app/help/verse-ending-rhyme-frequency-chart.php](php-description-162)
 - [app/help/viewing-a-quran-passage.php](php-description-163)
 - [app/help/welcome-to-quran-tools.php](php-description-164)
 - [app/help/word-association-tool.php](php-description-165)
 - [app/help/word-lists-lemmata.php](php-description-166)
 - [app/help/word-lists-nouns.php](php-description-167)
 - [app/help/word-lists-proper-nouns.php](php-description-168)
 - [app/help/word-lists-roots.php](php-description-169)
