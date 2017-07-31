select b.id, a.id,a.question as q, b.question as qs, a.answer from ybzkb.qa a left join ybzkb.qa_similar b on a.id=b.qid where b.question like '%税%' group by b.id order by a.id
