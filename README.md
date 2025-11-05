# Healthcare Price Transparency Services

Blockchain solution designed to bring transparency to healthcare pricing. Patients can compare procedure costs across providers, estimate their insurance coverage, review quality metrics, and make informed decisions about their care. The contract maintains verifiable pricing data that providers update directly.

Providers submit procedure pricing with base rates, insurance discounts, and cash pay options. Patients generate personalized insurance estimates showing coverage percentages and out-of-pocket costs. Quality metrics include success rates, patient satisfaction scores, and complication rates tied to specific providers. The decision support system helps patients weight price, quality, and location factors when choosing a provider.

Implemented using Clarity with proper authorization so only providers can update their own pricing. Percentage validations ensure quality metrics stay within 0-100 range. The decision scoring function calculates composite scores from multiple weighted factors to help patients compare options objectively.
