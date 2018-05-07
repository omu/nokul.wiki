## Validations

Her bir `attribute` için ayrı bir validates satırı ve aynı satırda validasyonlar. Eğer satır 120 satırı geçiyorsa, sığmayan validasyon hizalı şekilde alt satıra.

Öncelik sırası:

1. presence,
1. uniqueness,
1. numericality || length
1. diğerleri

```ruby
validates :type, presence: true
validates :district, presence: true
validates :unit_status, presence: true
validates :unit_instruction_type, presence: true
validates :yoksis_id, presence: true, uniqueness: true, numericality: { only_integer: true }
validates :name, presence: true, uniqueness: { scope: %i[ancestry unit_status_id] }
validates :duration, numericality: { only_integer: true }, allow_blank: true
```