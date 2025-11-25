# Grounded Intelligence: Implementation Guide

## Building Multi-Dimensional Training Datasets from Operational Data

**Companion Document to:** GROUNDED-INTELLIGENCE-TRAINING-MANIFESTO.md  
**Version:** 1.0  
**Date:** November 2025

---

## Quick Start

This guide provides practical implementation details for building grounded intelligence training datasets using the aggregated lookup document pattern.

---

## 1. Schema Design Patterns

### 1.1 The Universal Aggregation Pattern

```typescript
/**
 * Universal schema for any time-series operational data
 * Adaptable to any domain: retail, healthcare, education, logistics
 */
interface UniversalAggregatedSchema<T extends BaseItem = BaseItem> {
  // Identity & Configuration
  id: string;
  module: string;           // Domain identifier: "restaurant", "hospital", etc.
  version: string;          // Schema version for evolution
  
  // Temporal Configuration
  temporal: {
    granularity: 'hour' | 'day' | 'week' | 'month' | 'quarter' | 'year';
    timezone: string;
    fiscalYearStart?: number;  // Month (1-12) for fiscal year alignment
  };
  
  // Aggregation Configuration
  aggregation: {
    levels: string[];           // ["year", "month", "week", "day"]
    metrics: MetricDefinition[];
    dimensions: DimensionDefinition[];
  };
  
  // The Hierarchical Data
  data: AggregationNode<T>;
  
  // Metadata for Training
  training: {
    domain: string;
    industry: string;
    narrativeTemplates: string[];
    qualityScore: number;
    humanVerified: boolean;
  };
}

interface MetricDefinition {
  name: string;
  type: 'count' | 'sum' | 'average' | 'min' | 'max' | 'percentile';
  field: string;
  format: 'number' | 'currency' | 'percentage' | 'duration';
}

interface DimensionDefinition {
  name: string;
  field: string;
  type: 'category' | 'status' | 'location' | 'entity';
  values?: string[];  // Known values for categorical
}
```

### 1.2 Domain-Specific Extensions

**Restaurant Operations:**
```typescript
interface RestaurantItem extends BaseItem {
  orderId: string;
  timestamp: Date;
  tableNumber?: number;
  orderType: 'dine-in' | 'takeout' | 'delivery';
  items: {
    name: string;
    category: string;
    quantity: number;
    price: number;
  }[];
  total: number;
  paymentMethod: string;
  serverName?: string;
  preparationTime?: number;  // minutes
  customerRating?: number;
}
```

**Healthcare Operations:**
```typescript
interface HealthcareItem extends BaseItem {
  patientId: string;  // Anonymized
  admissionDate: Date;
  dischargeDate?: Date;
  department: string;
  diagnosis: string[];  // ICD codes
  procedures: string[];
  lengthOfStay: number;
  outcome: 'recovered' | 'transferred' | 'ongoing';
  resourceUtilization: {
    bedDays: number;
    procedureCount: number;
    medicationCount: number;
  };
}
```

**Educational Operations:**
```typescript
interface EducationalItem extends BaseItem {
  studentId: string;  // Anonymized
  courseId: string;
  enrollmentDate: Date;
  completionDate?: Date;
  assessments: {
    type: string;
    score: number;
    maxScore: number;
    date: Date;
  }[];
  attendance: {
    sessionsAttended: number;
    totalSessions: number;
  };
  status: 'enrolled' | 'completed' | 'withdrawn';
  finalGrade?: string;
}
```

---

## 2. Narrative Generation Pipeline

### 2.1 Template-Based Generation

```typescript
/**
 * Narrative templates with slot filling
 * Creates consistent, high-quality training narratives
 */
interface NarrativeTemplate {
  id: string;
  domain: string;
  type: 'summary' | 'detailed' | 'comparison' | 'anomaly' | 'trend';
  template: string;
  slots: SlotDefinition[];
  variations: string[];  // Alternative phrasings
}

const restaurantTemplates: NarrativeTemplate[] = [
  {
    id: 'monthly_summary',
    domain: 'restaurant',
    type: 'summary',
    template: '{month} {year} recorded {orderCount} orders totaling {revenue}. {peakInsight}',
    slots: [
      { name: 'month', source: 'aggregation.monthName' },
      { name: 'year', source: 'aggregation.year' },
      { name: 'orderCount', source: 'metrics.totalCount', format: 'number' },
      { name: 'revenue', source: 'metrics.totalAmount', format: 'currency' },
      { name: 'peakInsight', source: 'derived.peakDayNarrative' }
    ],
    variations: [
      'In {month} {year}, the restaurant processed {orderCount} orders for {revenue} in revenue. {peakInsight}',
      '{month} {year} performance: {orderCount} orders, {revenue} total revenue. {peakInsight}',
      'The restaurant saw {orderCount} orders during {month} {year}, generating {revenue}. {peakInsight}'
    ]
  },
  {
    id: 'peak_analysis',
    domain: 'restaurant',
    type: 'detailed',
    template: '{peakDay} emerged as the busiest day with {peakOrders} orders, representing {peakPercentage} of weekly volume. Peak hours concentrated between {peakStart} and {peakEnd}, driven primarily by {topCategory} orders.',
    slots: [
      { name: 'peakDay', source: 'derived.peakDayName' },
      { name: 'peakOrders', source: 'derived.peakDayOrders', format: 'number' },
      { name: 'peakPercentage', source: 'derived.peakDayPercentage', format: 'percentage' },
      { name: 'peakStart', source: 'derived.peakHourStart', format: 'time' },
      { name: 'peakEnd', source: 'derived.peakHourEnd', format: 'time' },
      { name: 'topCategory', source: 'derived.topItemCategory' }
    ],
    variations: [/* ... */]
  }
];
```

### 2.2 Derived Insights Engine

```typescript
/**
 * Calculate derived insights from raw aggregations
 * These become slots in narrative templates
 */
class InsightEngine {
  
  calculatePeakInsights(monthData: MonthAggregation): PeakInsights {
    const dailyTotals = this.getDailyTotals(monthData);
    const sorted = [...dailyTotals].sort((a, b) => b.count - a.count);
    
    const peak = sorted[0];
    const totalWeekly = dailyTotals.reduce((sum, d) => sum + d.count, 0);
    
    return {
      peakDayName: peak.dayName,
      peakDayOrders: peak.count,
      peakDayPercentage: (peak.count / totalWeekly) * 100,
      peakDayNarrative: this.generatePeakNarrative(peak, totalWeekly)
    };
  }
  
  calculateTrendInsights(yearData: YearAggregation): TrendInsights {
    const months = Object.values(yearData.months);
    const trend = this.calculateTrendDirection(months);
    
    return {
      overallTrend: trend.direction,
      trendPercentage: trend.percentage,
      bestMonth: trend.bestMonth,
      worstMonth: trend.worstMonth,
      trendNarrative: this.generateTrendNarrative(trend)
    };
  }
  
  calculateAnomalies(data: AggregationNode): AnomalyInsights[] {
    const anomalies: AnomalyInsights[] = [];
    
    // Statistical anomaly detection
    const values = this.extractMetricValues(data);
    const mean = this.calculateMean(values);
    const stdDev = this.calculateStdDev(values);
    
    values.forEach((v, i) => {
      const zScore = Math.abs((v.value - mean) / stdDev);
      if (zScore > 2) {
        anomalies.push({
          period: v.period,
          value: v.value,
          expected: mean,
          deviation: zScore,
          narrative: this.generateAnomalyNarrative(v, mean, zScore)
        });
      }
    });
    
    return anomalies;
  }
  
  private generatePeakNarrative(peak: DailyTotal, weeklyTotal: number): string {
    const percentage = ((peak.count / weeklyTotal) * 100).toFixed(1);
    
    if (parseFloat(percentage) > 25) {
      return `${peak.dayName} dominated with ${percentage}% of weekly orders.`;
    } else if (parseFloat(percentage) > 18) {
      return `${peak.dayName} led as the busiest day at ${percentage}% of volume.`;
    } else {
      return `Traffic distributed evenly, with ${peak.dayName} slightly ahead at ${percentage}%.`;
    }
  }
}
```

### 2.3 Multi-Style Narrative Generation

```typescript
/**
 * Generate narratives in multiple styles for training diversity
 */
class NarrativeStyler {
  
  generateExecutiveSummary(data: AggregatedLookupDocument): string {
    // High-level, numbers-focused, concise
    const insights = this.insightEngine.calculateAll(data);
    return `${data.config.label}: ${insights.totalCount.toLocaleString()} records, ` +
           `${this.formatCurrency(insights.totalAmount)} total. ` +
           `${insights.trendDirection} trend YoY.`;
  }
  
  generateDetailedAnalysis(data: AggregatedLookupDocument): string {
    // Comprehensive, section-based, thorough
    const sections = [
      this.generateOverviewSection(data),
      this.generateTrendSection(data),
      this.generatePeakAnalysisSection(data),
      this.generateAnomalySection(data),
      this.generateConclusionSection(data)
    ];
    return sections.join('\n\n');
  }
  
  generateConversational(data: AggregatedLookupDocument): string {
    // Natural, flowing, story-like
    return `Looking at the ${data.config.module} data, we can see an interesting story emerge. ` +
           `The year brought ${this.formatNumber(data.metadata.totalRecords)} transactions, ` +
           `with some notable patterns worth exploring...`;
  }
  
  generateBulletPoints(data: AggregatedLookupDocument): string {
    // Scannable, key-facts focused
    const insights = this.insightEngine.calculateAll(data);
    return [
      `• Total records: ${insights.totalCount.toLocaleString()}`,
      `• Total value: ${this.formatCurrency(insights.totalAmount)}`,
      `• Peak period: ${insights.peakPeriod}`,
      `• Trend: ${insights.trendDirection} (${insights.trendPercentage}%)`,
      `• Top performer: ${insights.topItem}`
    ].join('\n');
  }
  
  generateComparative(current: AggregatedLookupDocument, previous: AggregatedLookupDocument): string {
    // Period-over-period comparison narrative
    const currentInsights = this.insightEngine.calculateAll(current);
    const previousInsights = this.insightEngine.calculateAll(previous);
    
    const volumeChange = ((currentInsights.totalCount - previousInsights.totalCount) / previousInsights.totalCount) * 100;
    const revenueChange = ((currentInsights.totalAmount - previousInsights.totalAmount) / previousInsights.totalAmount) * 100;
    
    return `Compared to the previous period, volume ${volumeChange > 0 ? 'increased' : 'decreased'} ` +
           `by ${Math.abs(volumeChange).toFixed(1)}%, while revenue ` +
           `${revenueChange > 0 ? 'grew' : 'declined'} ${Math.abs(revenueChange).toFixed(1)}%.`;
  }
}
```

---

## 3. Training Pair Generation

### 3.1 Pair Structure

```typescript
/**
 * The core training pair structure
 * Links structured data to multiple narrative interpretations
 */
interface TrainingPair {
  // Unique identifier for the pair
  id: string;
  
  // Domain and categorization
  domain: string;
  industry: string;
  dataType: 'real' | 'synthetic' | 'augmented';
  
  // The structured intelligence
  structure: {
    schema: string;  // Schema version identifier
    data: AggregatedLookupDocument;
    
    // Extracted features for model input
    features: {
      metrics: Record<string, number>;
      dimensions: Record<string, string>;
      temporal: Record<string, string>;
      derived: Record<string, any>;
    };
  };
  
  // Multiple narrative outputs
  narratives: {
    primary: {
      type: string;
      text: string;
      tokens: number;
    };
    variations: {
      type: string;
      text: string;
      style: string;
    }[];
  };
  
  // Training metadata
  metadata: {
    created: Date;
    source: string;
    quality: {
      score: number;
      humanVerified: boolean;
      verificationDate?: Date;
    };
    usage: {
      trainable: boolean;
      restrictions?: string[];
    };
  };
  
  // Bidirectional training signals
  tasks: {
    structureToNarrative: boolean;  // Can generate narrative from structure
    narrativeToStructure: boolean;  // Can infer structure from narrative
    structureToStructure: boolean;  // Can transform between schemas
    narrativeToNarrative: boolean;  // Can summarize/expand
  };
}
```

### 3.2 Batch Generation Pipeline

```typescript
/**
 * Generate training pairs at scale
 */
class TrainingPairGenerator {
  
  private schemaRegistry: Map<string, SchemaDefinition>;
  private templateLibrary: Map<string, NarrativeTemplate[]>;
  private insightEngine: InsightEngine;
  private narrativeStyler: NarrativeStyler;
  
  async generateFromOperationalData(
    source: DataSource,
    options: GenerationOptions
  ): Promise<TrainingPair[]> {
    
    const pairs: TrainingPair[] = [];
    
    // 1. Extract and aggregate raw data
    const aggregations = await this.aggregateData(source, options.temporal);
    
    // 2. Generate pairs for each aggregation level
    for (const aggregation of aggregations) {
      
      // 3. Calculate derived insights
      const insights = this.insightEngine.calculateAll(aggregation);
      
      // 4. Generate multiple narrative styles
      const narratives = this.generateNarrativeVariations(aggregation, insights);
      
      // 5. Create training pair
      const pair = this.createTrainingPair(aggregation, insights, narratives);
      
      // 6. Quality validation
      if (this.validatePair(pair)) {
        pairs.push(pair);
      }
    }
    
    return pairs;
  }
  
  private generateNarrativeVariations(
    aggregation: AggregatedLookupDocument,
    insights: AllInsights
  ): NarrativeVariation[] {
    
    const variations: NarrativeVariation[] = [];
    
    // Template-based narratives
    const templates = this.templateLibrary.get(aggregation.config.module) || [];
    for (const template of templates) {
      const filled = this.fillTemplate(template, aggregation, insights);
      variations.push({ type: template.type, style: 'template', text: filled });
      
      // Add template variations
      for (const variation of template.variations) {
        const varFilled = this.fillTemplate({ ...template, template: variation }, aggregation, insights);
        variations.push({ type: template.type, style: 'template-variation', text: varFilled });
      }
    }
    
    // Style-based narratives
    variations.push({
      type: 'summary',
      style: 'executive',
      text: this.narrativeStyler.generateExecutiveSummary(aggregation)
    });
    
    variations.push({
      type: 'detailed',
      style: 'analysis',
      text: this.narrativeStyler.generateDetailedAnalysis(aggregation)
    });
    
    variations.push({
      type: 'summary',
      style: 'conversational',
      text: this.narrativeStyler.generateConversational(aggregation)
    });
    
    variations.push({
      type: 'summary',
      style: 'bullet',
      text: this.narrativeStyler.generateBulletPoints(aggregation)
    });
    
    return variations;
  }
}
```

---

## 4. Quality Assurance

### 4.1 Validation Rules

```typescript
/**
 * Ensure training pair quality
 */
class TrainingPairValidator {
  
  validate(pair: TrainingPair): ValidationResult {
    const errors: string[] = [];
    const warnings: string[] = [];
    
    // Structure validation
    if (!this.validateStructure(pair.structure)) {
      errors.push('Invalid structure format');
    }
    
    // Narrative validation
    for (const narrative of [pair.narratives.primary, ...pair.narratives.variations]) {
      if (narrative.text.length < 50) {
        warnings.push(`Narrative too short: ${narrative.type}`);
      }
      
      if (this.containsPlaceholders(narrative.text)) {
        errors.push(`Unfilled placeholders in: ${narrative.type}`);
      }
      
      if (!this.narrativeMatchesStructure(narrative.text, pair.structure)) {
        errors.push(`Narrative inconsistent with structure: ${narrative.type}`);
      }
    }
    
    // Numerical consistency
    const extractedNumbers = this.extractNumbers(pair.narratives.primary.text);
    const structureNumbers = this.getStructureNumbers(pair.structure);
    
    for (const num of extractedNumbers) {
      if (!this.numberExistsInStructure(num, structureNumbers)) {
        warnings.push(`Narrative contains number not in structure: ${num}`);
      }
    }
    
    // Calculate quality score
    const score = this.calculateQualityScore(errors.length, warnings.length);
    
    return {
      valid: errors.length === 0,
      score,
      errors,
      warnings
    };
  }
  
  private narrativeMatchesStructure(narrative: string, structure: any): boolean {
    // Extract key facts from structure
    const facts = this.extractFacts(structure);
    
    // Check narrative mentions key facts accurately
    let matchCount = 0;
    for (const fact of facts) {
      if (this.narrativeSupportsFact(narrative, fact)) {
        matchCount++;
      }
    }
    
    // Require at least 70% fact coverage
    return (matchCount / facts.length) >= 0.7;
  }
}
```

### 4.2 Human Verification Workflow

```typescript
/**
 * Human-in-the-loop verification for high-quality pairs
 */
interface VerificationTask {
  pairId: string;
  structure: AggregatedLookupDocument;
  narrative: string;
  
  questions: {
    accurateNumbers: boolean;      // Are the numbers in narrative accurate?
    accurateTrends: boolean;       // Are trends/comparisons accurate?
    naturalLanguage: boolean;      // Does it read naturally?
    appropriateDetail: boolean;    // Right level of detail?
    noHallucination: boolean;      // No invented facts?
  };
  
  corrections?: {
    original: string;
    corrected: string;
    reason: string;
  }[];
}
```

---

## 5. Dataset Formats

### 5.1 JSON Lines Format (Recommended)

```jsonl
{"id":"pair_001","domain":"restaurant","structure":{"data":{...}},"narrative":"January 2024...","task":"s2n"}
{"id":"pair_002","domain":"restaurant","structure":{"data":{...}},"narrative":"The restaurant saw...","task":"s2n"}
```

### 5.2 Parquet Format (For Scale)

```python
import pyarrow as pa
import pyarrow.parquet as pq

schema = pa.schema([
    ('id', pa.string()),
    ('domain', pa.string()),
    ('structure', pa.string()),  # JSON string
    ('narrative', pa.string()),
    ('task', pa.string()),
    ('quality_score', pa.float32()),
    ('tokens', pa.int32())
])
```

### 5.3 HuggingFace Dataset Format

```python
from datasets import Dataset, Features, Value

features = Features({
    'id': Value('string'),
    'domain': Value('string'),
    'structure': Value('string'),
    'narrative': Value('string'),
    'task': Value('string'),
    'quality_score': Value('float32')
})

dataset = Dataset.from_generator(
    generator_function,
    features=features
)
```

---

## 6. Training Configurations

### 6.1 Multi-Task Training Setup

```yaml
# Training configuration for grounded intelligence
model:
  base: "llama-3-8b"  # Or appropriate base model
  
tasks:
  structure_to_narrative:
    weight: 0.4
    input_format: "Generate a narrative for: {structure}"
    output_format: "{narrative}"
    
  narrative_to_structure:
    weight: 0.3
    input_format: "Extract structured data from: {narrative}"
    output_format: "{structure}"
    
  structure_qa:
    weight: 0.2
    input_format: "Given {structure}, answer: {question}"
    output_format: "{answer}"
    
  narrative_transform:
    weight: 0.1
    input_format: "Summarize/expand: {narrative}"
    output_format: "{transformed_narrative}"

data:
  domains:
    - restaurant: 0.2
    - healthcare: 0.2
    - education: 0.2
    - logistics: 0.2
    - finance: 0.2
    
  quality_threshold: 0.8
  human_verified_boost: 1.5
```

### 6.2 Evaluation Metrics

```python
class GroundedIntelligenceEval:
    """Evaluation metrics for grounded intelligence models"""
    
    def evaluate_structure_to_narrative(self, prediction, reference, structure):
        return {
            'bleu': self.calculate_bleu(prediction, reference),
            'rouge': self.calculate_rouge(prediction, reference),
            'factual_accuracy': self.check_facts_against_structure(prediction, structure),
            'numerical_accuracy': self.check_numbers_against_structure(prediction, structure),
            'completeness': self.check_coverage(prediction, structure)
        }
    
    def evaluate_narrative_to_structure(self, prediction, reference):
        return {
            'schema_validity': self.validate_schema(prediction),
            'field_accuracy': self.compare_fields(prediction, reference),
            'value_accuracy': self.compare_values(prediction, reference),
            'relationship_preservation': self.check_relationships(prediction, reference)
        }
    
    def evaluate_grounding(self, model, test_set):
        """Overall grounding quality metric"""
        scores = []
        
        for example in test_set:
            # Generate narrative from structure
            narrative = model.generate(example['structure'])
            
            # Extract structure from generated narrative
            extracted = model.extract(narrative)
            
            # Compare extracted to original
            round_trip_score = self.compare_structures(example['structure'], extracted)
            scores.append(round_trip_score)
        
        return {
            'grounding_score': np.mean(scores),
            'grounding_std': np.std(scores)
        }
```

---

## 7. Getting Started

### 7.1 Minimum Viable Dataset

To begin experimenting with grounded intelligence training:

1. **Choose a domain** (restaurant, retail, etc.)
2. **Collect 1000 operational records**
3. **Aggregate into lookup documents** (year/month/day)
4. **Generate 5 narrative styles** per aggregation
5. **Validate 20% manually**
6. **Export in JSONL format**

### 7.2 Scaling Up

For production-scale datasets:

1. **Multiple domains** (10+)
2. **100k+ operational records per domain**
3. **Automated narrative generation pipeline**
4. **10% human verification**
5. **Quality scoring and filtering**
6. **Regular refresh with new data**

### 7.3 Community Contribution

We encourage sharing:
- **Schema definitions** for new domains
- **Narrative templates** and variations
- **Anonymized datasets** for research
- **Evaluation benchmarks**
- **Training configurations** and results

---

## Appendix: Code Repository Structure

```
grounded-intelligence/
├── schemas/
│   ├── universal.ts
│   ├── restaurant.ts
│   ├── healthcare.ts
│   └── education.ts
├── generators/
│   ├── aggregation.ts
│   ├── narrative.ts
│   └── pairs.ts
├── validators/
│   ├── structure.ts
│   ├── narrative.ts
│   └── quality.ts
├── training/
│   ├── configs/
│   ├── scripts/
│   └── evaluation/
├── datasets/
│   ├── restaurant/
│   ├── healthcare/
│   └── education/
└── docs/
    ├── MANIFESTO.md
    └── IMPLEMENTATION.md
```

---

**Ready to ground your models in structured reality?**

Start with your operational data. Every transaction is a training signal waiting to be mapped.


