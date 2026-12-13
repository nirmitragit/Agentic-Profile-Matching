# State machine

Generated from the compiled graph (`build_graph().get_graph().draw_mermaid()`). Solid arrows are fixed edges; dashed arrows are conditional routes chosen from the user's message.

```mermaid
graph TD;
	__start__([start]):::first
	parse_jd(parse_jd<br/>read JD or request)
	extract_requirements(extract_requirements<br/>must, nice, min years)
	search_resumes(search_resumes<br/>round 1: screen 100 to 10)
	rank_candidates(rank_candidates<br/>round 2: deep analysis)
	generate_report(generate_report<br/>round 3: hire / borderline / no-hire)
	human_feedback(human_feedback<br/>interrupt, wait for user)
	refine_requirements(refine_requirements<br/>apply change, save previous ranking)
	answer_question(answer_question<br/>compare, why, questions, details, help)
	__end__([end]):::last
	__start__ --> parse_jd;
	parse_jd --> extract_requirements;
	extract_requirements --> search_resumes;
	search_resumes --> rank_candidates;
	rank_candidates --> generate_report;
	generate_report --> human_feedback;
	human_feedback -.refine.-> refine_requirements;
	human_feedback -.compare / why / questions / details / help.-> answer_question;
	human_feedback -.done.-> __end__;
	refine_requirements -.changed.-> search_resumes;
	refine_requirements -.no change.-> human_feedback;
	answer_question --> human_feedback;
	classDef default fill:#f2f0ff,line-height:1.2
	classDef first fill-opacity:0
	classDef last fill:#bfb6fc
```

## Reading the loop

- The loop that matters most is `refine_requirements -> search_resumes -> rank_candidates -> generate_report -> human_feedback`. Every change to the requirements goes through all three screening rounds again, so the shortlist and the decisions always match the current requirements.
- `answer_question` never changes the requirements or the ranking. It only reads them.
- `human_feedback` is the only node that waits for the user. The graph is paused there, and its state is kept by the checkpointer until the next message arrives.
