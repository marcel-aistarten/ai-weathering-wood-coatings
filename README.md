# AI Weathering for Exterior Wood Coatings

AI project for automated weathering assessment of exterior wood coatings from photos.

Final project for the Building AI course.

## Summary

This project proposes an AI tool that evaluates the outdoor weathering of exterior wood coatings from photographs. The goal is to make coating assessment faster, more consistent, and easier to scale by using image analysis to support visual scoring of defects such as graying, cracking, flaking, and overall weathering. Building AI course project.

## Background

Exterior wood coatings used on doors, window frames, fences, sheds, and other outdoor wooden surfaces are exposed to sunlight, rain, moisture, temperature changes, fungi, and general outdoor wear. Over time, this leads to visible degradation such as discoloration, graying, cracking, flaking, fungal growth, and loss of protection.

Today, many weathering assessments are still done visually by trained specialists. This can work well, but it is also time-consuming and partly subjective. Different people may score the same panel slightly differently, especially when large numbers of test panels must be evaluated over long exposure times.

This problem is relevant for paint and coatings companies that develop exterior wood coatings and need to compare durability over time. It is especially important in product development and quality evaluation, where consistent scoring can support better decisions.

My personal motivation is that I see an opportunity to use AI in a practical industrial setting where it can help experts work faster and more consistently. I chose exterior wood coatings as a first application because the defects are often clearly visible and because the use case is focused enough for a realistic first AI project.

In the long term, this idea could also help improve the durability of coating systems by generating faster and more consistent feedback on how paints perform in real outdoor conditions. After an initial phase based on controlled test images, a later phase could expand the system with real-world user-submitted photos. This would allow the AI to learn from a wider range of climates, exposure conditions, and application situations, making the system stronger and more broadly useful over time.

## How is it used?

The solution would be used by paint and coatings companies that test exterior wood coatings for consumer or professional outdoor use.

A typical workflow would be:

1. Coated wood panels are exposed outdoors.
2. At regular intervals, the panels are photographed.
3. The AI system analyzes the image and predicts scores for selected weathering criteria.
4. A user reviews the result and stores the score in a database or report.
5. Over time, the system helps compare coating systems and monitor performance trends.

In a later stage, the same platform could also be used beyond formal test panels. Homeowners, painters, retailers, or maintenance professionals could upload real-world photos of coated wooden surfaces such as fences, sheds, doors, or window frames. These field images could help extend the system from controlled durability testing to broader real-life performance monitoring.

The software could support three types of customers:

* **Type 1:** companies starting from scratch, using the software with a pre-trained AI model and standard photo instructions
* **Type 2:** companies that already have photos and historical scores, so the software can connect to their existing data
* **Type 3:** companies that want to keep their own scoring system, so the software needs a conversion layer from the standard AI output to the customer’s own scale

The main users would be:

* R&D teams
* laboratory staff
* weathering specialists
* quality teams
* technical managers

In a later phase, the system could also involve additional users who contribute field images or use the tool in practice, such as:

* homeowners
* professional painters
* paint retailers or advisors
* maintenance professionals
* inspectors or service teams

The system should support expert judgment, not replace it completely.

## Data sources and AI methods

The project depends on image data and expert scores.

Possible data sources include:

* photographs of coated outdoor exposure panels
* historical weathering image databases
* expert ratings for visible defects
* metadata such as date, exposure time, coating type, wood type, and test location
* in a later phase, user-submitted field photos of coated wooden surfaces in real outdoor environments
* optional contextual information such as region, orientation, exposure to sun or rain, and age of the coating system

The most useful first targets for AI would be visible properties such as:

* general weathering
* discoloration
* graying
* cracking
* flaking
* fungal growth

These are suitable because they can often be observed visually from images.

### AI methods

Possible AI methods for this project are:

* **computer vision** for analyzing panel images
* **image classification** for predicting defect scores
* **segmentation** for identifying damaged areas
* **supervised learning** using images with expert labels
* **transfer learning** using existing image models as a starting point
* **calibration models** for adapting the system to customer-specific rating systems

A simple first prototype could focus on only four outputs:

* general weathering
* discoloration
* graying
* cracking

This would make the first version easier to train and validate.

## Challenges

This project does not solve everything.

First, not every important coating property can be judged reliably from a standard photograph. Some properties need separate instruments or special test methods.

Second, image quality is critical. Differences in lighting, angle, focus, background, or white balance can affect the result. At the start, a controlled photo setup would probably be necessary. A later expansion using public or user-submitted photos would create additional challenges. Real-world images are much less standardized than controlled test photos. They may differ in camera quality, lighting, angle, distance, cleanliness of the surface, and background. There may also be privacy concerns if photos include houses, people, or location-related information. For this reason, field-photo use should be treated as a later development phase, not as the starting point.

Third, human scores are not perfect ground truth. Experts may disagree slightly, which means the training data itself may contain variation.

Fourth, the system would not replace outdoor testing itself. It would only support the evaluation of visible results from that testing.

There are also practical and ethical challenges:

* customer data may be confidential
* different companies may use different scoring systems
* users may trust AI too much if uncertainty is not shown
* the model may perform better on some coating types than others

## What next?

This project could grow in several stages.

### Phase 1
Build a prototype for exterior wood coatings with a controlled photo setup and four scoring outputs:

* general weathering
* discoloration
* graying
* cracking

This phase would focus on standardized images of test panels and expert-rated training data.

### Phase 2
Expand the system with real-world field photos submitted by users such as homeowners, painters, retailers, or maintenance professionals.

This phase could help the AI learn from a wider range of environmental conditions and practical use cases, such as different climates, exposure directions, maintenance histories, and coating ages. It could also make the system more useful for large-scale monitoring of coating performance in practice.

### Phase 3
Add more criteria such as:

* flaking
* fungal growth
* dirt pick-up

At this stage, the system could combine controlled test data and real-world field data.

### Phase 4
Support customer-specific calibration and score conversion, so companies can keep using their own internal rating systems.

### Phase 5
Expand the system into a broader software platform with:

* dashboards
* trend analysis over time
* comparison of coating systems
* image history
* export to reports or lab systems

To move forward, I would need:

* access to labeled image datasets
* support from people with computer vision expertise
* time to build and test a prototype
* feedback from real users in coating evaluation
* eventually, access to carefully consented real-world field photos

## Acknowledgments

* This idea is inspired by the practical challenge of assessing weathering in exterior wood coatings, a field in which I have experience.
* The project structure follows the Building AI course final project format.
* No external code, images, or private company documents are included.
* If open-source code, models, or images are added later, they should be credited properly and used according to their licenses.
