WITH last_price AS (
  SELECT p.nomenclature_id, p.price_value FROM price p
  WHERE p.price_date = (SELECT MAX(price_date) FROM price x WHERE x.nomenclature_id = p.nomenclature_id)
),
material_cost AS (
  SELECT sm.specification_id, SUM(sm.quantity * lp.price_value) AS cost
  FROM specification_material sm JOIN last_price lp ON lp.nomenclature_id = sm.material_id
  GROUP BY sm.specification_id
),
operation_cost AS (
  SELECT so.specification_id, SUM(so.time_norm * so.quantity * lp.price_value) AS cost
  FROM specification_operation so JOIN last_price lp ON lp.nomenclature_id = so.operation_id
  GROUP BY so.specification_id
)
SELECT co.customer_order_id, co.order_number, p.partner_name, n.nomenclature_name AS product,
       coi.quantity,
       COALESCE(mc.cost,0) AS material_cost_per_unit,
       COALESCE(oc.cost,0) AS operation_cost_per_unit,
       ROUND(coi.quantity * (COALESCE(mc.cost,0) + COALESCE(oc.cost,0)),2) AS total_cost
FROM customer_order co
JOIN partner p               ON p.partner_id = co.partner_id
JOIN customer_order_item coi ON coi.customer_order_id = co.customer_order_id
JOIN nomenclature n          ON n.nomenclature_id = coi.product_id
JOIN specification s         ON s.product_id = coi.product_id
LEFT JOIN material_cost mc   ON mc.specification_id = s.specification_id
LEFT JOIN operation_cost oc  ON oc.specification_id = s.specification_id
ORDER BY co.customer_order_id;
