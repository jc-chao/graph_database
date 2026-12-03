To model **Public Affairs & Stakeholder Relationship Management**, your graph typically tracks **who** holds influence (legislators, regulators, staffers), **where** they sit (committees, agencies, organizations), **what** policies/bills they shape, and **how** your team interacts with them.

Here is how to seed and query a realistic public affairs dataset in Neo4j Desktop.

---

### Step 1: Open the Query Console in Neo4j Desktop

1. Ensure your `local-instance` status is **Active / Running**.
2. Click **Open** (or the **Query** tab) on your instance card to open the interactive Cypher editor.

---

### Step 2: Create Stakeholder, Organization & Policy Nodes

Copy and paste this block into the top query bar and click **Run** (the play button):

```cypher
// 1. External Stakeholders (Legislators, Regulators, Staffers)
CREATE (sen:Stakeholder {
  id: "STK-001",
  name: "Sen. Elena Vance",
  role: "Senator",
  party: "Independent",
  region: "APAC-North",
  influence_score: 92,
  is_confidential: false
})
CREATE (staff:Stakeholder {
  id: "STK-002",
  name: "Marcus Lim",
  role: "Senior Legislative Aide",
  region: "APAC-North",
  influence_score: 74,
  is_confidential: false
})
CREATE (reg:Stakeholder {
  id: "STK-003",
  name: "Dr. Priya Nair",
  role: "Director of AI Governance",
  region: "APAC-South",
  influence_score: 88,
  is_confidential: true
})

// 2. Institutions & Committees
CREATE (comm:Organization {
  name: "Digital Economy & AI Committee",
  type: "Legislative Committee"
})
CREATE (agency:Organization {
  name: "National Infocomm Authority",
  type: "Regulatory Agency"
})

// 3. Bills / Policy Initiatives
CREATE (bill1:Policy {
  code: "BILL-2026-14",
  title: "AI Transparency & Safety Act",
  status: "Committee Review"
})
CREATE (bill2:Policy {
  code: "BILL-2026-29",
  title: "Cross-Border Data Flow Framework",
  status: "Drafting"
})

// 4. Internal Team Member??
CREATE (pa:InternalOwner {
  name: "Sarah Tan",
  team: "Government Affairs"
})

```

---

### Step 3: Connect Nodes with Relationship Edges

Run this second block to create typed, weighted edges representing reporting lines, legislative co-sponsorship, and engagement history:

```cypher
// Organizational & Reporting Ties
//It finds the existing Stakeholder node with ID "STK-001" and the Organization node named "Digital Economy & AI Committee", then creates a directed :CHAIRS relationship from the stakeholder to the organization with the property since: "2025-01".
//In Neo4j, relationship type names like CHAIRS, REPORTS_TO, or SPONSORS aren't built-in keywords—they are custom domain labels
MATCH (sen:Stakeholder {id: "STK-001"}), (comm:Organization {name: "Digital Economy & AI Committee"})
CREATE (sen)-[:CHAIRS {since: "2025-01"}]->(comm);

MATCH (staff:Stakeholder {id: "STK-002"}), (sen:Stakeholder {id: "STK-001"})
CREATE (staff)-[:REPORTS_TO {weight: 0.95}]->(sen);

MATCH (reg:Stakeholder {id: "STK-003"}), (agency:Organization {name: "National Infocomm Authority"})
CREATE (reg)-[:LEADS_DIVISION]->(agency);

// Policy & Co-Sponsorship Ties
MATCH (sen:Stakeholder {id: "STK-001"}), (bill1:Policy {code: "BILL-2026-14"})
CREATE (sen)-[:SPONSORS {stance: "Author"}]->(bill1);

MATCH (reg:Stakeholder {id: "STK-003"}), (bill1:Policy {code: "BILL-2026-14"})
CREATE (reg)-[:ADVISES_ON {stance: "Supportive"}]->(bill1);

MATCH (sen:Stakeholder {id: "STK-001"}), (bill2:Policy {code: "BILL-2026-29"})
CREATE (sen)-[:CO_SPONSORS {stance: "Supportive"}]->(bill2);

MATCH (reg:Stakeholder {id: "STK-003"}), (bill2:Policy {code: "BILL-2026-29"})
CREATE (reg)-[:CO_SPONSORS {stance: "Neutral"}]->(bill2);

// Internal Engagement & Warm Paths
MATCH (pa:InternalOwner {name: "Sarah Tan"}), (staff:Stakeholder {id: "STK-002"})
CREATE (pa)-[:ENGAGED {
  last_contact: "2026-11-18",
  channel: "Briefing",
  sentiment: "Positive",
  weight: 0.85
}]->(staff);

```

---

### Step 4: Inspect and Traverse the Graph

Run these queries one by one to see the visual graph and test typical public affairs lookups:

1. **Visualize the full stakeholder network:**
```cypher
MATCH (n)-[r]->(m)
RETURN n, r, m

```


2. **Find warm introduction paths to a key decision-maker (`Sen. Elena Vance`):**
```cypher
MATCH path = (owner:InternalOwner)-[*1..2]->(target:Stakeholder {name: "Sen. Elena Vance"})
RETURN path

```


3. **Find stakeholders collaborating on the same bill (Co-Sponsorship network):**
```cypher
MATCH (s1:Stakeholder)-[r1]->(p:Policy)<-[r2]-(s2:Stakeholder)
WHERE s1 <> s2
RETURN s1, r1, p, r2, s2

```


4. **Filter out confidential records (simulating ABAC / access control):**
```cypher
MATCH (s:Stakeholder)-[r]->(target)
WHERE s.is_confidential = false
RETURN s, r, target

```