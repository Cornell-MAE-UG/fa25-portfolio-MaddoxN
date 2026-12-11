---
layout: project
title: "The Boeing 737 MAX and MCAS: An Engineering Ethics Case Study"
description: Case study of the Boeing 737 MAX
technologies: 
image: /assets/images/ACS_Model.png
---

## Background

The 737 Max was a commercial airliner developed by Boeing as part of its 737 product line. The CFM LEAP-1B turbofan engine was chosen for the aircraft, but it had to be mounted further forward and higher on the wing. The placement of these engines induced a moment that caused the aircraft to pitch up at high angles of attack, which was not within regulation. To deal with this problem, Boeing added a controller, called MCAS, that trimmed the horizontal stabilizer to counteract the pitching moment. This made the aircraft's handling smoother and closer to what pilots were used to on previous Boeing planes.

The MCAS system was designed to take data from only one angle-of-attack sensor. On October 29, 2018, at 6:20 a.m., Lion Air 610 took off with a faulty angle-of-attack sensor that returned an angle 21 degrees higher than the correct value, and the MCAS system was connected to this sensor. Since MCAS was designed to activate at high angles of attack, it repeatedly commanded nose-down stabilizer trim, overwhelming the crew's own trim inputs. The plane crashed into the ocean, killing all 189 people on board. A similar MCAS-induced crash killed all 157 people on board Ethiopian 302.

## Stakeholders

The primary stakeholders are passengers, pilots and flight crew, engineers and executives at Boeing, and FAA regulators. Passengers and flight crew are the groups affected by the safety of the Boeing 737 Max, whereas the engineers and executives at Boeing and FAA regulators are the groups with the power to make decisions about the aircraft. This means the stakeholders were divided by incentives: safety is paramount for most flyers, whereas engineers, executives, and FAA regulators are often motivated by customer demands and profit. This made it easy for these groups to look past the risk posed by the MCAS system.

## Boeing Negligence

There is evidence that Boeing knew of the risk but deemed it acceptable because of external pressure. In a simulator session, one pilot took over 10 seconds to respond to the horizontal stabilizer trim, and this pilot reported that the situation was catastrophic. This early test of the MCAS system contradicted Boeing's safety assertion that pilot competence was enough to mitigate the risk of runaway MCAS activation and that a pilot would be able to respond within 4 seconds, but the issue was swept under the rug.

## Crew Response

Internal documents show that engineers believed unintentional MCAS activations would be easily recognizable to pilots and flight crews, and that pilots would have sufficient control authority to counteract these trims. Boeing estimated a reaction time of 4 seconds. As it turned out, MCAS overwhelmed the crew with incessant trim commands every few seconds until the crash, and the crew did not react fast enough to counteract them. Additionally, flight crews were not informed about the MCAS system. The AOA Disagree alert was inoperative on most aircraft at the time, making it even more difficult for the crew to diagnose that a faulty sensor was causing the unintended trims.

## Engineer Responsibility

A question one may ask is: How much responsibility should engineers bear for the MCAS failure? Redundancy is an attribute of a system that ensures a catastrophic failure can only occur after several independent failures, and it is an essential feature of any safe product. ASME's first fundamental canon says: "Engineers shall hold paramount the safety, health and welfare of the public in the performance of their professional duties." This canon means that public safety comes before any other consideration, so additional work to make the MCAS system safe should have been the priority of all engineers working on it, regardless of their surrounding environment. In general, engineers are the gatekeepers of engineering power and have the responsibility to apply that power in a way that contributes positively to wellbeing.

## Conclusion

Multiple parties share responsibility for the catastrophes caused by MCAS's unintended activation due to a faulty AOA sensor. Boeing relied too heavily on crew action for risk management rather than designing a safer system. The engineers who designed the system bear responsibility for not engineering redundancy. Finally, the mistakes the crew made were foreseeable from Boeing's internal testing reports, as the AOA sensor failure created a cacophony of warnings the crew was not able to respond to before the crash.