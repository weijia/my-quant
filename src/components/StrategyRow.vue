<template>
  <tr class="strategy-row">
    <td v-if="visibleColumns.includes('name')" class="name-cell">
      <div class="name-cell-inner" :title="strategy.manualNotes || strategy.notes || ''">
        <span>{{ strategy.name }}</span>
        <span v-if="strategy.stockCode" class="stock-code">[{{ strategy.stockCode }}]</span>
      </div>
    </td>
    
    <td v-if="visibleColumns.includes('quantity')" class="quantity-cell">
      {{ strategy.netPosition || 0 }}
    </td>

    <td v-if="visibleColumns.includes('dynamicHoldings')" class="dynamic-holdings-cell">
      <div v-if="dynamicHolding" class="holding-info">
        <div class="holding-quantity">{{ dynamicHolding.quantity }}</div>
        <div class="holding-bottom">
          <span class="holding-value">{{ formatMarketValue(dynamicHolding.marketValue) }}</span>
          <span class="holding-profit" :class="dynamicHolding.profit >= 0 ? 'text-profit' : 'text-loss'">
            {{ formatDynamicProfit(dynamicHolding.profit) }}
          </span>
        </div>
      </div>
      <span v-else class="no-holding">-</span>
    </td>

    <td v-if="visibleColumns.includes('marketValue')" class="market-value-cell">
      {{ strategy.marketValue || '-' }}
    </td>

    <!-- 监控合并进来的列：当前价 + 网格（顺序须与列目录中 price/grid_* 一致） -->
    <StrategyMonitorCells
      :strategy="strategy"
      :remote-strategies="remoteStrategies"
      :visible-columns="visibleColumns"
    />
    
    <td v-if="visibleColumns.includes('profitLoss')" class="text-right">
      <span :class="getProfitLossClass(strategy.profitLoss)">{{ strategy.profitLoss || '-' }}</span>
    </td>
    
    <td v-if="visibleColumns.includes('dividendYield')" class="text-right">
      {{ strategy.fiveYearAvgDividendYield || '-' }}%
    </td>
    
    <td v-if="visibleColumns.includes('changePercent')" class="text-right">
      <span :class="getChangeClass(displayChangePercent)">{{ displayChangePercent || '-' }}</span>
    </td>
    
    <td v-if="visibleColumns.includes('decreasePercentage')" class="decrease-pct-cell">
      <span :class="getDecreaseColorClass(strategy.decreasePercentage)">{{ strategy.decreasePercentage ? '-' + strategy.decreasePercentage : '-' }}%</span>
    </td>
    
    <td v-if="visibleColumns.includes('trendIcon')" class="trend-icon-cell">
      <span 
        class="trend-icon" 
        :class="getTrendIconClass(localTrend)"
        @mouseenter="openTrendTip($event)"
        @mousemove="moveTrendTip"
        @mouseleave="closeTrendTip"
        @click="openTrendTip($event)"
      >{{ getTrendIcon(localTrend) }}</span>
    </td>
    
    <td v-if="visibleColumns.includes('positionBias')" class="position-bias-cell">
      <div class="bias-buttons">
        <button class="bias-btn bias-increase" :class="{ active: bias === 'increase' }" @click="setBias('increase')" title="增持">增持</button>
        <button class="bias-btn bias-decrease" :class="{ active: bias === 'decrease' }" @click="setBias('decrease')" title="减持">减持</button>
        <button class="bias-btn bias-neutral" :class="{ active: bias === 'neutral' }" @click="setBias('neutral')" title="中性">中性</button>
      </div>
      <div v-if="updatedAt" class="bias-elapsed" :class="validityClass" :title="'设置时间: ' + updatedAtDisplay">{{ elapsedText }}</div>
      <div v-else class="bias-elapsed bias-unset">未设置</div>
    </td>

    <td v-if="visibleColumns.includes('autoTrend')">
      <div class="trend-container">
        <select 
          v-model="localTrend" 
          @change="updateTrend"
          :class="['trend-select', getTrendClass(localTrend)]"
        >
          <option value="unset">未设置</option>
          <option value="trend_unknown">未知趋势</option>
          <option value="trend_up">上涨趋势</option>
          <option value="trend_down">下跌趋势</option>
          <option value="trend_breakdown">下跌破位</option>
          <option value="trend_oscillation">震荡趋势</option>
        <option value="trend_pullback">回踩趋势</option>
        <option value="high_volatility">高波动率</option>
        <option value="medium_volatility">中等波动率</option>
        <option value="low_volatility">低波动率</option>
      </select>
      <span 
        v-if="trendUpdatedAt" 
        class="trend-timestamp"
        :class="getTrendAgeClass(trendUpdatedAt)"
        :title="trendTimestampTitle"
      >{{ formatTrendTimestamp(trendUpdatedAt) }}</span>
      </div>
    </td>

    <td v-if="visibleColumns.includes('strategyType')" class="strategy-type-cell">
      <div class="strategy-type-wrapper">
        <select
          v-model="localStrategyName"
          @change="updateStrategySelection"
          class="strategy-select"
          :class="{ 'manual-selected': localStrategyName && localStrategyName !== 'auto' }"
        >
          <option value="auto">自动 ({{ getAutoStrategyName() }})</option>
          <option v-for="tpl in availableStrategyTemplates" :key="tpl.name" :value="tpl.name">
            {{ tpl.name }}
          </option>
        </select>
        <div class="strategy-btn-row">
          <button @click="executeStrategyScript" class="execute-strategy-btn" :title="`按量执行策略脚本生成条件单 数量:${getEffectiveTradeVolume()}股`">
            <svg xmlns="http://www.w3.org/2000/svg" width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polygon points="5 3 19 12 5 21 5 3"/></svg>
            <span class="btn-amount">{{ formatAmount(totalTradeAmount) || '-' }}</span>
            <span v-if="getButtonCount('strategyVolume') > 0" class="btn-count">{{ getButtonCount('strategyVolume') }}</span>
          </button>
          <button @click="executeStrategyByAmount" class="execute-strategy-btn amount-btn" :title="`按额执行策略脚本生成条件单 金额:${defaultTradeAmount || 26000}元`">
            <svg xmlns="http://www.w3.org/2000/svg" width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><line x1="12" y1="1" x2="12" y2="23"/><path d="M17 5H9.5a3.5 3.5 0 0 0 0 7h5a3.5 3.5 0 0 1 0 7H6"/></svg>
            <span class="btn-amount">{{ formatAmount(defaultTradeAmount) || '2.6万' }}</span>
            <span v-if="getButtonCount('strategyAmount') > 0" class="btn-count">{{ getButtonCount('strategyAmount') }}</span>
          </button>
        </div>
        <div class="strategy-btn-row">
          <!-- 自动上涨条件单 -->
          <button @click="executeStrategyBuyOnly" class="execute-strategy-btn buy-only-btn" :title="`自动上涨条件单（按量） 数量:${getEffectiveTradeVolume()}股`">
            <svg xmlns="http://www.w3.org/2000/svg" width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polyline points="23 6 13.5 15.5 8.5 10.5 1 18"/><polyline points="17 6 23 6 23 12"/></svg>
            <span class="btn-amount">{{ formatAmount(totalTradeAmount) || '-' }}</span>
            <span v-if="getButtonCount('strategyBuyOnlyVolume') > 0" class="btn-count">{{ getButtonCount('strategyBuyOnlyVolume') }}</span>
          </button>
          <button @click="executeStrategyBuyOnlyByAmount" class="execute-strategy-btn buy-only-amount-btn" :title="`自动上涨条件单（按额） 金额:${defaultTradeAmount || 26000}元`">
            <svg xmlns="http://www.w3.org/2000/svg" width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polyline points="23 6 13.5 15.5 8.5 10.5 1 18"/><polyline points="17 6 23 6 23 12"/><line x1="12" y1="1" x2="12" y2="23"/></svg>
            <span class="btn-amount">{{ formatAmount(defaultTradeAmount) || '2.6万' }}</span>
            <span v-if="getButtonCount('strategyBuyOnlyAmount') > 0" class="btn-count">{{ getButtonCount('strategyBuyOnlyAmount') }}</span>
          </button>
        </div>
        <div class="strategy-btn-row">
          <!-- 自动下跌条件单 -->
          <button @click="executeStrategySellOnly" class="execute-strategy-btn sell-only-btn" :title="`自动下跌条件单（按量） 数量:${getEffectiveTradeVolume()}股`">
            <svg xmlns="http://www.w3.org/2000/svg" width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polyline points="23 18 13.5 8.5 8.5 13.5 1 6"/><polyline points="17 18 23 18 23 12"/></svg>
            <span class="btn-amount">{{ formatAmount(totalTradeAmount) || '-' }}</span>
            <span v-if="getButtonCount('strategySellOnlyVolume') > 0" class="btn-count">{{ getButtonCount('strategySellOnlyVolume') }}</span>
          </button>
          <button @click="executeStrategySellOnlyByAmount" class="execute-strategy-btn sell-only-amount-btn" :title="`自动下跌条件单（按额） 金额:${defaultTradeAmount || 26000}元`">
            <svg xmlns="http://www.w3.org/2000/svg" width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polyline points="23 18 13.5 8.5 8.5 13.5 1 6"/><polyline points="17 18 23 18 23 12"/><line x1="12" y1="1" x2="12" y2="23"/></svg>
            <span class="btn-amount">{{ formatAmount(defaultTradeAmount) || '2.6万' }}</span>
            <span v-if="getButtonCount('strategySellOnlyAmount') > 0" class="btn-count">{{ getButtonCount('strategySellOnlyAmount') }}</span>
          </button>
        </div>
      </div>
    </td>

    <td v-if="visibleColumns.includes('oscillationGrid')">
      <!-- 远程网格策略 -->
      <div v-if="remoteGridData.length > 0">
        <div
          v-for="(g, gi) in remoteGridData"
          :key="'rg-' + gi"
          class="grid-info remote-grid"
          style="cursor: help;"
          @mouseenter="showGridTip(g, $event)"
          @mousemove="moveGridTip($event)"
          @mouseleave="hideGridTip()"
        >
          <span>网格: {{ g.gridSpacing }}元</span>
          <span class="trade-amount">× {{ g.tradeVolume }}股</span>
        </div>
      </div>
      <!-- 本地网格配置（fallback） -->
      <div
        v-else-if="strategy.oscillationGridSize"
        class="grid-info"
        style="cursor: help;"
        @mouseenter="showGridTip({ local: true }, $event)"
        @mousemove="moveGridTip($event)"
        @mouseleave="hideGridTip()"
      >
        <span>网格: {{ strategy.oscillationGridSize }}元</span>
        <span class="trade-amount">× {{ strategy.oscillationTradeAmount }}股</span>
      </div>
      <span v-else>-</span>
    </td>
    
    <td v-if="visibleColumns.includes('decreaseStrategy')">
      <!-- 远程下跌条件单 -->
      <div v-if="remoteDecreaseData.length > 0">
        <div v-for="(d, di) in remoteDecreaseData" :key="'rd-' + di" class="strategy-tag remote-condition">
          {{ d.deltaPercentage }}%/{{ d.tradeVolume }}股
        </div>
      </div>
      <!-- 本地下跌策略（fallback） -->
      <div v-else-if="strategy.decreaseStrategies && strategy.decreaseStrategies.length > 0">
        <div 
          v-for="(decrease, index) in strategy.decreaseStrategies.slice(0, 3)" 
          :key="index"
          class="strategy-tag"
        >
          {{ decrease.deltaPercentage || decrease.deltaAmount }}%/{{ decrease.tradeVolume }}股
        </div>
        <span v-if="strategy.decreaseStrategies.length > 3" class="more-count">
          +{{ strategy.decreaseStrategies.length - 3 }}
        </span>
      </div>
      <span v-else>-</span>
    </td>
    
    <td v-if="visibleColumns.includes('increaseStrategy')">
      <!-- 远程上涨条件单 -->
      <div v-if="remoteIncreaseData.length > 0">
        <div v-for="(d, di) in remoteIncreaseData" :key="'ri-' + di" class="strategy-tag remote-condition">
          {{ d.deltaPercentage }}%/{{ d.tradeVolume }}股
        </div>
      </div>
      <!-- 本地加仓策略（fallback） -->
      <div v-else-if="strategy.increaseStrategies && strategy.increaseStrategies.length > 0">
        <div 
          v-for="(increase, index) in strategy.increaseStrategies.slice(0, 3)" 
          :key="index"
          class="strategy-tag"
        >
          {{ increase.deltaPercentage || increase.deltaAmount }}%/{{ increase.tradeVolume }}股
        </div>
        <span v-if="strategy.increaseStrategies.length > 3" class="more-count">
          +{{ strategy.increaseStrategies.length - 3 }}
        </span>
      </div>
      <span v-else>-</span>
    </td>
    
    <td v-if="visibleColumns.includes('manualNotes')" class="notes-cell">
      <span :title="strategy.manualNotes">{{ strategy.manualNotes || '-' }}</span>
    </td>
    
    <!-- 条件配置：交易金额、数量、价格和涨跌幅 -->
    <td v-if="visibleColumns.includes('conditionConfig')" class="condition-config-cell">
      <div class="settings-inputs">
        <div class="setting-item">
          <span class="setting-label">额</span>
          <input 
            v-model.number="defaultTradeAmount" 
            type="number" 
            class="setting-input"
            placeholder="26000"
            min="0"
            step="1000"
            @change="saveTradeSettings"
          />
        </div>
        <div class="setting-item">
          <span class="setting-label">量</span>
          <input 
            :value="defaultTradeVolume ?? getQuarterPosition()"
            @input="defaultTradeVolume = Number($event.target.value) || null"
            type="number" 
            class="setting-input"
            :placeholder="getQuarterPosition().toString()"
            min="0"
            step="100"
            @change="saveTradeSettings"
          />
        </div>
        <div class="setting-item" :class="{ 'price-missing': !effectivePrice }">
          <span class="setting-label">价</span>
          <input 
            :value="manualPrice ?? (strategy.currentPrice || '')"
            @input="manualPrice = Number($event.target.value) || null"
            type="number" 
            class="setting-input"
            placeholder="输入价格"
            min="0"
            step="0.01"
          />
        </div>
        <div class="setting-item total-display">
          <span class="setting-label">总</span>
          <span class="total-amount" :class="{ 'zero': !totalTradeAmount }">
            {{ totalTradeAmount ? formatAmount(totalTradeAmount) : '-' }}
          </span>
        </div>
        <div class="setting-item">
          <span class="setting-label">涨%</span>
          <input 
            v-model.number="conditionPct" 
            type="number" 
            class="setting-input"
            placeholder="0.01"
            min="0.01"
            step="0.1"
            @change="saveConditionPct"
          />
        </div>
        <div class="quick-set-btns">
          <button @click="setDefaultVolumeFull" class="quick-set-btn" title="设置为全额持仓">1/1</button>
          <button @click="setDefaultVolumeHalf" class="quick-set-btn" title="设置为1/2持仓">1/2</button>
          <button @click="setDefaultVolumeQuarter" class="quick-set-btn" title="设置为1/4持仓">1/4</button>
          <button @click="setDefaultVolumeEighth" class="quick-set-btn" title="设置为1/8持仓">1/8</button>
        </div>
        <div class="condition-config-actions">
          <button @click="resetConditionConfig" class="config-action-btn reset-btn" :class="{ 'has-custom-config': hasCustomConfig }" title="重置为默认配置">
            <svg xmlns="http://www.w3.org/2000/svg" width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M3 12a9 9 0 1 0 9-9 9.75 9.75 0 0 0-6.74 2.74L3 12"/><path d="M3 3v9h9"/></svg>
            重置
            <span v-if="hasCustomConfig" class="config-indicator"></span>
          </button>
        </div>
      </div>
    </td>

    <!-- 条件单：6个按钮（基于额和量，使用条件配置中的涨跌幅） -->
    <td v-if="visibleColumns.includes('conditionOrder')" class="condition-order-cell">
      <div class="condition-order-btns">
        <!-- 基于金额（额）的按钮组 -->
        <div class="condition-group amount-group">
          <div class="condition-info">
            <span class="condition-amount amount-based">{{ formatAmount(defaultTradeAmount) || '-' }}</span>
            <span class="condition-pct">±{{ conditionPct }}%</span>
          </div>
          <div class="condition-group-btns">
            <button 
              @click="handleConditionAmountBuy" 
              class="condition-order-btn amount-buy-btn"
              :disabled="sendingConditionAmountBuy || !effectivePrice"
              :title="`上涨${conditionPct}%买入 金额:${defaultTradeAmount || 26000} 数量:${calculateVolumeFromAmount(defaultTradeAmount || 26000, effectivePrice || 10)}`"
            >
              {{ sendingConditionAmountBuy ? '...' : '额↑买' }}<span v-if="getButtonCount('amountBuy') > 0" class="btn-count">{{ getButtonCount('amountBuy') }}</span>
            </button>
            <button 
              @click="handleConditionAmountSell" 
              class="condition-order-btn amount-sell-btn"
              :disabled="sendingConditionAmountSell || !effectivePrice"
              :title="`下跌${conditionPct}%卖出 金额:${defaultTradeAmount || 26000} 数量:${calculateVolumeFromAmount(defaultTradeAmount || 26000, effectivePrice || 10)}`"
            >
              {{ sendingConditionAmountSell ? '...' : '额↓卖' }}<span v-if="getButtonCount('amountSell') > 0" class="btn-count">{{ getButtonCount('amountSell') }}</span>
            </button>
            <button 
              @click="handleConditionAmountBoth" 
              class="condition-order-btn amount-both-btn"
              :disabled="sendingConditionAmountBoth || !effectivePrice"
              :title="`上涨${conditionPct}%买入+下跌${conditionPct}%卖出 金额:${defaultTradeAmount || 26000} 数量:${calculateVolumeFromAmount(defaultTradeAmount || 26000, effectivePrice || 10)}`"
            >
              {{ sendingConditionAmountBoth ? '...' : '额双向' }}<span v-if="getButtonCount('amountBoth') > 0" class="btn-count">{{ getButtonCount('amountBoth') }}</span>
            </button>
          </div>
        </div>
        <!-- 基于数量（量）的按钮组 -->
        <div class="condition-group volume-group">
          <div class="condition-info">
            <span class="condition-amount volume-based">{{ formatAmount(totalTradeAmount) || '-' }}</span>
            <span class="condition-pct">±{{ conditionPct }}%</span>
          </div>
          <div class="condition-group-btns">
            <button 
              @click="handleConditionVolumeBuy" 
              class="condition-order-btn volume-buy-btn"
              :disabled="sendingConditionVolumeBuy"
              :title="`上涨${conditionPct}%买入 金额:${Math.round(getEffectiveTradeVolume() * (effectivePrice || 0))} 数量:${getEffectiveTradeVolume()}`"
            >
              {{ sendingConditionVolumeBuy ? '...' : '量↑买' }}<span v-if="getButtonCount('volumeBuy') > 0" class="btn-count">{{ getButtonCount('volumeBuy') }}</span>
            </button>
            <button 
              @click="handleConditionVolumeSell" 
              class="condition-order-btn volume-sell-btn"
              :disabled="sendingConditionVolumeSell"
              :title="`下跌${conditionPct}%卖出 金额:${Math.round(getEffectiveTradeVolume() * (effectivePrice || 0))} 数量:${getEffectiveTradeVolume()}`"
            >
              {{ sendingConditionVolumeSell ? '...' : '量↓卖' }}<span v-if="getButtonCount('volumeSell') > 0" class="btn-count">{{ getButtonCount('volumeSell') }}</span>
            </button>
            <button 
              @click="handleConditionVolumeBoth" 
              class="condition-order-btn volume-both-btn"
              :disabled="sendingConditionVolumeBoth"
              :title="`上涨${conditionPct}%买入+下跌${conditionPct}%卖出 金额:${Math.round(getEffectiveTradeVolume() * (effectivePrice || 0))} 数量:${getEffectiveTradeVolume()}`"
            >
              {{ sendingConditionVolumeBoth ? '...' : '量双向' }}<span v-if="getButtonCount('volumeBoth') > 0" class="btn-count">{{ getButtonCount('volumeBoth') }}</span>
            </button>
          </div>
        </div>
        <!-- 收市买入/卖出按钮 -->
        <div class="market-close-row">
          <button 
            @click="handleMarketCloseBuy" 
            class="condition-order-btn market-close-btn"
            :class="{ 'active': hasMarketCloseBuyFlag }"
            :disabled="sendingMarketCloseBuy || !strategy.stockCode"
            :title="marketCloseBuyTime 
              ? `收市买入 上涨0.1%买入 金额:${Math.round(getEffectiveTradeVolume() * (effectivePrice || 0))} 数量:${getEffectiveTradeVolume()}股（2:45左右执行）\n设置时间: ${marketCloseBuyTime} ${isMarketCloseBuyToday ? '✓ 今天' : '✗ 非今天'}` 
              : `收市买入 上涨0.1%买入 金额:${Math.round(getEffectiveTradeVolume() * (effectivePrice || 0))} 数量:${getEffectiveTradeVolume()}股（2:45左右执行）`"
          >
            {{ sendingMarketCloseBuy ? '...' : (hasMarketCloseBuyFlag ? '收市✓' : '收市买') }}<span v-if="getButtonCount('marketCloseBuy') > 0" class="btn-count">{{ getButtonCount('marketCloseBuy') }}</span>
          </button>
          <button 
            @click="handleMarketCloseSell" 
            class="condition-order-btn market-close-btn market-close-sell-btn"
            :class="{ 'active': hasMarketCloseSellFlag }"
            :disabled="sendingMarketCloseSell || !strategy.stockCode"
            :title="marketCloseSellTime 
              ? `收市卖出 下跌0.1%卖出 金额:${Math.round(getEffectiveTradeVolume() * (effectivePrice || 0))} 数量:${getEffectiveTradeVolume()}股（2:45左右执行）\n设置时间: ${marketCloseSellTime} ${isMarketCloseSellToday ? '✓ 今天' : '✗ 非今天'}` 
              : `收市卖出 下跌0.1%卖出 金额:${Math.round(getEffectiveTradeVolume() * (effectivePrice || 0))} 数量:${getEffectiveTradeVolume()}股（2:45左右执行）`"
          >
            {{ sendingMarketCloseSell ? '...' : (hasMarketCloseSellFlag ? '收卖✓' : '收市卖') }}<span v-if="getButtonCount('marketCloseSell') > 0" class="btn-count">{{ getButtonCount('marketCloseSell') }}</span>
          </button>
        </div>
      </div>
    </td>
    
    <!-- 上一次卖出成交价：WebDAV orders 归档聚合（含条件单与网格单），按 股票代码 + 账户类型 取最近一笔 -->
    <td v-if="visibleColumns.includes('lastConditionSellPrice')" class="last-sell-price-cell" :title="lastConditionSell.title">
      <div class="last-sell-container">
        <span :class="{ 'last-sell-price': lastConditionSell.hasData, 'last-sell-empty': !lastConditionSell.hasData }">
          {{ lastConditionSell.text }}
        </span>
        <span
          v-if="lastConditionSellTime"
          class="trend-timestamp"
          :class="getTrendAgeClass(lastConditionSellTime)"
          :title="'上次卖出成交时间: ' + new Date(lastConditionSellTime).toLocaleString('zh-CN')"
        >{{ formatTrendTimestamp(lastConditionSellTime) }}</span>
      </div>
    </td>

    <!-- 快捷：金额显示 + 百分比输入 + 3个按钮 -->
    <td v-if="visibleColumns.includes('quickOrder')" class="quick-order-cell">
      <div class="quick-info">
        <span class="quick-amount">{{ formatAmount(totalTradeAmount) || '-' }}</span>
        <input
          v-model.number="quickOrderPct"
          type="number"
          class="quick-pct-input"
          min="0"
          step="0.1"
          title="快捷下单触发百分比"
        />
        <span class="quick-pct-unit">%</span>
      </div>
      <div class="quick-btn-col">
        <button
          class="quick-order-btn buy-btn"
          @click="handleQuickBuy"
          :disabled="!strategy.stockCode || sendingBuy"
          :title="`上涨${quickOrderPct}%买入 金额:${Math.round(getEffectiveTradeVolume() * (effectivePrice || 0))} 数量:${getEffectiveTradeVolume()}`"
        >
          {{ sendingBuy ? '...' : '↑买' }}<span v-if="getButtonCount('quickBuy') > 0" class="btn-count">{{ getButtonCount('quickBuy') }}</span>
        </button>
        <button
          class="quick-order-btn sell-btn"
          @click="handleQuickSell"
          :disabled="!strategy.stockCode || sendingSell"
          :title="`下跌${quickOrderPct}%卖出 金额:${Math.round(getEffectiveTradeVolume() * (effectivePrice || 0))} 数量:${getEffectiveTradeVolume()}`"
        >
          {{ sendingSell ? '...' : '↓卖' }}<span v-if="getButtonCount('quickSell') > 0" class="btn-count">{{ getButtonCount('quickSell') }}</span>
        </button>
        <button
          class="quick-order-btn both-btn"
          @click="handleQuickBoth"
          :disabled="!strategy.stockCode || sendingBoth"
          :title="`上涨${quickOrderPct}%买入及下跌${quickOrderPct}%卖出 金额:${Math.round(getEffectiveTradeVolume() * (effectivePrice || 0))} 数量:${getEffectiveTradeVolume()}`"
        >
          {{ sendingBoth ? '...' : '双向' }}<span v-if="getButtonCount('quickBoth') > 0" class="btn-count">{{ getButtonCount('quickBoth') }}</span>
        </button>
      </div>
    </td>
    
    <!-- 固定一键买入：上涨0.5%买入，金额上限1.2万元 -->
    <td v-if="visibleColumns.includes('quickBuyFixed')" class="quick-buy-fixed-cell">
      <button
        class="condition-order-btn amount-buy-btn"
        @click="handleQuickBuyFixed"
        :disabled="!strategy.stockCode || !effectivePrice || sendingQuickBuyFixed"
        :title="`上涨0.5%买入 上限1.2万元 数量:${calculateVolumeFromAmount(12000, effectivePrice || 0) || '-'}`"
      >
        {{ sendingQuickBuyFixed ? '...' : '0.5%↑买≤1.2万' }}<span v-if="getButtonCount('quickBuyFixed') > 0" class="btn-count">{{ getButtonCount('quickBuyFixed') }}</span>
      </button>
    </td>

    <!-- 固定一键买入：上涨0.01%买入，金额上限6000元 -->
    <td v-if="visibleColumns.includes('quickBuyFixedSmall')" class="quick-buy-fixed-cell">
      <button
        class="condition-order-btn amount-buy-btn"
        @click="handleQuickBuyFixedSmall"
        :disabled="!strategy.stockCode || !effectivePrice || sendingQuickBuyFixedSmall"
        :title="`上涨0.01%买入 上限6000元 数量:${calculateVolumeFromAmount(6000, effectivePrice || 0) || '-'}`"
      >
        {{ sendingQuickBuyFixedSmall ? '...' : '0.01%↑买≤6000' }}<span v-if="getButtonCount('quickBuyFixedSmall') > 0" class="btn-count">{{ getButtonCount('quickBuyFixedSmall') }}</span>
      </button>
    </td>
    
    <!-- 高级设置：上涨/下跌趋势的买卖百分比 -->
    <td v-if="visibleColumns.includes('advancedOrderSettings')" class="advanced-settings-cell">
      <div class="config-rows">
        <div class="config-row">
          <span class="config-label up">↑</span>
          <input 
            v-model.number="upTrendBuyPct" 
            type="number" 
            class="config-input"
            placeholder="买%"
            min="0"
            step="0.1"
            @change="saveConditionConfig"
          />
          <input 
            v-model.number="upTrendSellPct" 
            type="number" 
            class="config-input"
            placeholder="卖%"
            min="0"
            step="0.1"
            @change="saveConditionConfig"
          />
        </div>
        <div class="config-row">
          <span class="config-label down">↓</span>
          <input 
            v-model.number="downTrendSellPct" 
            type="number" 
            class="config-input"
            placeholder="卖%"
            min="0"
            step="0.1"
            @change="saveConditionConfig"
          />
          <input 
            v-model.number="downTrendBuyPct" 
            type="number" 
            class="config-input"
            placeholder="买%"
            min="0"
            step="0.1"
            @change="saveConditionConfig"
          />
        </div>
      </div>
    </td>
    
    <!-- 高级快捷：2个按钮（使用条件配置的百分比，按金额计算数量） -->
    <td v-if="visibleColumns.includes('advancedOrder')" class="advanced-order-cell">
      <div class="advanced-order-btns">
        <button
          class="advanced-order-btn amount-buy-btn"
          @click="handleAdvancedUpTrendBuy"
          :disabled="!strategy.stockCode || sendingAdvancedUpTrendBuy || !effectivePrice"
          :title="effectivePrice ? `上涨${upTrendBuyPct || 0.01}%买入 + 下跌${upTrendSellPct || 0.5}%卖出\n数量: ${getAdvancedOrderVolume()}股\n金额: ${defaultTradeAmount || 26000}元` : '请先输入价格'"
        >
          {{ sendingAdvancedUpTrendBuy ? '...' : `↑买${getAdvancedOrderVolume()}` }}
        </button>
        <button
          class="advanced-order-btn amount-sell-btn"
          @click="handleAdvancedDownTrendSell"
          :disabled="!strategy.stockCode || sendingAdvancedDownTrendSell || !effectivePrice"
          :title="effectivePrice ? `下跌${downTrendSellPct || 0.01}%卖出 + 上涨${downTrendBuyPct || 0.5}%买入\n数量: ${getAdvancedOrderVolume()}股\n金额: ${defaultTradeAmount || 26000}元` : '请先输入价格'"
        >
          {{ sendingAdvancedDownTrendSell ? '...' : `↓卖${getAdvancedOrderVolume()}` }}
        </button>
      </div>
    </td>

    <td v-if="visibleColumns.includes('stockAnalysis')" class="stock-analysis-cell">
      <div v-if="strategy.stockAnalysis" class="stock-analysis-content">
        <span class="stock-analysis-action" :class="'action-' + strategy.stockAnalysis.action" :title="strategy.stockAnalysis.reason">{{ strategy.stockAnalysis.action }}</span>
        <span v-if="strategy.stockAnalysis.reason" class="stock-analysis-reason" :title="strategy.stockAnalysis.reason">{{ strategy.stockAnalysis.reason }}</span>
        <span v-if="strategy.stockAnalysis._generatedAt" class="stock-analysis-time" :title="strategy.stockAnalysis._generatedAt">{{ formatAnalysisTime(strategy.stockAnalysis._generatedAt) }}</span>
      </div>
      <span v-else class="stock-analysis-empty">-</span>
    </td>

    <td v-if="visibleColumns.includes('adx')" class="adx-cell">
      <div v-if="strategy.adx != null" class="adx-content" @click="showAdxTip = !showAdxTip">
        <span class="adx-value" :class="getAdxClass(strategy.adx)" :title="getAdxTooltip(strategy.adx)">
          {{ strategy.adx.toFixed(1) }}
        </span>
        <span class="adx-hint" :class="getAdxClass(strategy.adx)">{{ getAdxHint(strategy.adx) }}</span>
        <span v-if="showAdxTip" class="trend-tip adx-tip" @click.stop="showAdxTip = false">
          ADX: {{ strategy.adx.toFixed(1) }} · {{ getAdxTooltip(strategy.adx) }}
          <template v-if="strategy.plusDi != null || strategy.minusDi != null">
            <br>+DI: {{ strategy.plusDi != null ? strategy.plusDi.toFixed(1) : '-' }} · -DI: {{ strategy.minusDi != null ? strategy.minusDi.toFixed(1) : '-' }}
          </template>
        </span>
      </div>
      <span v-else class="adx-empty">-</span>
    </td>

    <td v-if="visibleColumns.includes('actions')" class="actions-cell">
      <button class="action-btn edit-btn" @click="$emit('edit', strategy)" title="编辑">
        <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
          <path d="M17 3a2.85 2.83 0 1 1 4 4L7.5 20.5 2 22l1.5-5.5Z"/>
          <path d="m15 5 4 4"/>
        </svg>
      </button>
      <button class="action-btn delete-btn" @click="$emit('delete', strategy.id)" title="删除">
        <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
          <path d="M3 6h18"/>
          <path d="M19 6v14c0 1-1 2-2 2H7c-1 0-2-1-2-2V6"/>
          <path d="M8 6V4c0-1 1-2 2-2h4c1 0 2 1 2 2v2"/>
        </svg>
      </button>
      <button class="action-btn condition-btn" @click="$emit('batch-condition', strategy)" title="批量条件单">
        <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
          <path d="M12 6v12"/>
          <path d="m8 10 4-4 4 4"/>
        </svg>
      </button>
    </td>
  </tr>

  <!-- 网格详情悬浮提示（Teleport 到 body，避免被表格 overflow:hidden 裁剪） -->
  <Teleport to="body">
    <div
      v-if="gridTipVisible"
      ref="gridTipEl"
      class="grid-detail-tip"
      :style="gridTipStyle"
    >{{ gridTipText }}</div>
  </Teleport>

  <!-- 「势」列 tooltip：趋势方向 / 来源 / 更新时间 / 已持续时长（Teleport 到 body，避免被表格滚动容器裁剪） -->
  <Teleport to="body">
    <div
      v-if="trendTipVisible"
      ref="trendTipEl"
      class="trend-detail-tip"
      :style="trendTipStyle"
    >{{ trendTooltipText }}</div>
  </Teleport>
</template>

<script setup>
import { ref, computed, watch, onMounted, onUnmounted, nextTick } from 'vue'
import mqttConditionService from '../services/MQTTConditionService.js'
import mqttPriceService from '../services/MQTTPriceService'
import StrategyMonitorCells from './strategy/StrategyMonitorCells.vue'
import { normalizeCode } from '../utils/stockCode'
import clickCounterService from '../services/ClickCounterService.js'
import appConfigService from '../services/AppConfigService.js'
import { webdavImportService } from '../services/WebDAVImportService.js'
import { now } from '../composables/useNow.js'
import {
  lastConditionSellMap,
  lastConditionSellStatus,
  lookupLastConditionSell,
  describeLastConditionSell
} from '../utils/LastConditionSell.js'

// 移动端检测
const isMobile = ref(window.innerWidth <= 768)
window.addEventListener('resize', () => {
  isMobile.value = window.innerWidth <= 768
})

const props = defineProps({
  strategy: {
    type: Object,
    required: true
  },
  visibleColumns: {
    type: Array,
    default: () => []
  },
  useMarginTrade: {
    type: Boolean,
    default: true
  },
  holdingsMap: {
    type: Map,
    default: () => new Map()
  },
  remoteStrategies: {
    type: Object,
    default: () => ({ founder: { default: null, credit: null }, pingan: null })
  }
})

// 「上一次卖出成交价」：共享 Map 由 StrategyList / HomeView 在载入或 WebDAV 同步后刷新
const lastConditionSellInfo = computed(() => lookupLastConditionSell(
  lastConditionSellMap.value,
  props.strategy.stockCode,
  props.strategy.accountType,
  props.strategy.provider
))
const lastConditionSell = computed(() => describeLastConditionSell(
  lastConditionSellInfo.value,
  lastConditionSellStatus.value
))
// 成交时间即该价格的变化时间；优先用聚合时算好的 epoch 时间戳，避免原始字符串解析失败
const lastConditionSellTime = computed(() => {
  const info = lastConditionSellInfo.value
  if (!info) return null
  const value = info.timestamp || info.time || null
  if (!value) return null
  return Number.isNaN(new Date(value).getTime()) ? null : value
})

// 点击计数器
const buttonCounts = ref({})

const loadButtonCounts = () => {
  const counts = {}
  const buttons = ['quickBuy', 'quickSell', 'quickBoth', 'amountBuy', 'amountSell', 'amountBoth', 'volumeBuy', 'volumeSell', 'volumeBoth', 'marketCloseBuy', 'marketCloseSell', 'strategyVolume', 'strategyAmount', 'strategyBuyOnlyVolume', 'strategyBuyOnlyAmount', 'strategySellOnlyVolume', 'strategySellOnlyAmount', 'quickBuyFixedSmall']
  buttons.forEach(btn => {
    counts[btn] = clickCounterService.getCount(props.strategy.id, btn)
  })
  buttonCounts.value = counts
}

const getButtonCount = (buttonType) => {
  return buttonCounts.value[buttonType] || 0
}

const incrementCount = (buttonType) => {
  const newCount = clickCounterService.increment(props.strategy.id, buttonType)
  buttonCounts.value[buttonType] = newCount
}

const emit = defineEmits(['edit', 'delete', 'update-trend', 'batch-condition', 'execute-strategy', 'execute-strategy-by-amount', 'update-strategy-selection', 'update-trade-settings', 'update-condition-config'])

// 手动输入的价格（当 currentPrice 为空时使用）
const manualPrice = ref(null)

// 实时行情（MQTT）：涨跌幅优先取实时报价，缺失时回退策略自身携带的值
const liveQuote = computed(() => mqttPriceService.quotes.get(normalizeCode(props.strategy.stockCode)))
const displayChangePercent = computed(() => liveQuote.value?.changePct ?? props.strategy.changePercent)

// 策略选择
const localStrategyName = ref(props.strategy.selectedStrategyName || 'auto')

// 条件配置（上涨趋势/下跌趋势的买卖百分比）
const upTrendBuyPct = ref(props.strategy.upTrendBuyPct ?? 0.01)
const upTrendSellPct = ref(props.strategy.upTrendSellPct ?? 0.5)
const downTrendSellPct = ref(props.strategy.downTrendSellPct ?? 0.01)
const downTrendBuyPct = ref(props.strategy.downTrendBuyPct ?? 0.5)

// 条件单按钮发送状态（6个按钮）
const sendingConditionAmountBuy = ref(false)
const sendingConditionAmountSell = ref(false)
const sendingConditionAmountBoth = ref(false)
const sendingConditionVolumeBuy = ref(false)
const sendingConditionVolumeSell = ref(false)
const sendingConditionVolumeBoth = ref(false)

// 收市买入按钮状态
const sendingMarketCloseBuy = ref(false)
const hasMarketCloseBuyFlag = ref(false)
const marketCloseBuyTime = ref('')
const isMarketCloseBuyToday = ref(false)

// 收市卖出按钮状态
const sendingMarketCloseSell = ref(false)
const hasMarketCloseSellFlag = ref(false)
const marketCloseSellTime = ref('')
const isMarketCloseSellToday = ref(false)

// 检查是否是今天（东八区）
const isTodayInCST = (isoString) => {
  if (!isoString) return false
  const date = new Date(isoString)
  const now = new Date()
  // 转换为东八区日期字符串比较
  const dateStr = date.toLocaleDateString('zh-CN', { timeZone: 'Asia/Shanghai' })
  const nowStr = now.toLocaleDateString('zh-CN', { timeZone: 'Asia/Shanghai' })
  return dateStr === nowStr
}

// 加载收市买入标记（从统一配置，支持多账户）
const loadMarketCloseBuyFlag = () => {
  console.log(`[StrategyRow] loadMarketCloseBuyFlag 被调用, strategy.id=${props.strategy?.id}`)
  if (props.strategy.id) {
    // 获取该股票的所有收市买配置
    const allConfigs = appConfigService.getAllMarketCloseConfigsForStock(props.strategy.stockCode)
    console.log(`[StrategyRow] 从 appConfigService 获取配置:`, allConfigs)
    
    if (allConfigs.length > 0) {
      hasMarketCloseBuyFlag.value = true
      // 获取第一个配置的时间信息（兼容旧数据：只有 createdAt ISO 字符串）
      const firstConfig = allConfigs[0].config
      if (firstConfig.createdAtDisplay) {
        marketCloseBuyTime.value = firstConfig.createdAtDisplay
      } else if (firstConfig.createdAt) {
        // 旧数据兼容：将 ISO 字符串格式化为东八区显示
        const d = new Date(firstConfig.createdAt)
        marketCloseBuyTime.value = d.toLocaleString('zh-CN', {
          timeZone: 'Asia/Shanghai',
          year: 'numeric',
          month: '2-digit',
          day: '2-digit',
          hour: '2-digit',
          minute: '2-digit'
        })
      } else {
        marketCloseBuyTime.value = ''
      }
      isMarketCloseBuyToday.value = isTodayInCST(firstConfig.createdAt)
      console.log(`[StrategyRow] 已加载 ${allConfigs.length} 个账户配置, 时间:${marketCloseBuyTime.value}, 今天:${isMarketCloseBuyToday.value}`)
    } else {
      hasMarketCloseBuyFlag.value = false
      marketCloseBuyTime.value = ''
      isMarketCloseBuyToday.value = false
    }
    console.log(`[StrategyRow] hasMarketCloseBuyFlag 设置为: ${hasMarketCloseBuyFlag.value}`)
  } else {
    console.log(`[StrategyRow] strategy.id 为空，无法加载收市买状态`)
  }
}

// 加载收市卖出标记
const loadMarketCloseSellFlag = () => {
  console.log(`[StrategyRow] loadMarketCloseSellFlag 被调用, strategy.id=${props.strategy?.id}`)
  if (props.strategy.id) {
    const allConfigs = appConfigService.getAllMarketCloseSellConfigsForStock(props.strategy.stockCode)
    console.debug(`[StrategyRow] 从 appConfigService 获取收市卖配置:`, allConfigs)
    
    if (allConfigs.length > 0) {
      hasMarketCloseSellFlag.value = true
      const firstConfig = allConfigs[0].config
      if (firstConfig.createdAtDisplay) {
        marketCloseSellTime.value = firstConfig.createdAtDisplay
      } else if (firstConfig.createdAt) {
        const d = new Date(firstConfig.createdAt)
        marketCloseSellTime.value = d.toLocaleString('zh-CN', {
          timeZone: 'Asia/Shanghai',
          year: 'numeric',
          month: '2-digit',
          day: '2-digit',
          hour: '2-digit',
          minute: '2-digit'
        })
      } else {
        marketCloseSellTime.value = ''
      }
      isMarketCloseSellToday.value = isTodayInCST(firstConfig.createdAt)
      console.log(`[StrategyRow] 已加载 ${allConfigs.length} 个收市卖账户配置, 时间:${marketCloseSellTime.value}, 今天:${isMarketCloseSellToday.value}`)
    } else {
      hasMarketCloseSellFlag.value = false
      marketCloseSellTime.value = ''
      isMarketCloseSellToday.value = false
    }
    console.log(`[StrategyRow] hasMarketCloseSellFlag 设置为: ${hasMarketCloseSellFlag.value}`)
  } else {
    console.log(`[StrategyRow] strategy.id 为空，无法加载收市卖状态`)
  }
}

// ========== 持仓倾向（增持/减持/中性，跨设备同步） ==========
const bias = ref(null)
const updatedAt = ref(null)
const updatedAtDisplay = ref('')
let uploadBiasTimer = null

// 从 AppConfig 读取当前行的持仓倾向
const loadPositionBias = () => {
  const cfg = appConfigService.getPositionBiasForStock(props.strategy.stockCode)
  bias.value = cfg?.bias || null
  updatedAt.value = cfg?.updatedAt || null
  updatedAtDisplay.value = cfg?.updatedAtDisplay || ''
}

// 改动后防抖上传到 WebDAV（跨设备同步）
const scheduleUploadBias = () => {
  if (uploadBiasTimer) clearTimeout(uploadBiasTimer)
  uploadBiasTimer = setTimeout(() => {
    webdavImportService.uploadAppConfig().then((ok) => {
      if (ok) console.log('[positionBias] 已同步到 WebDAV')
    })
  }, 800)
}

// 设置/取消持仓倾向（再次点击当前已选项可清除）
const setBias = (b) => {
  const code = props.strategy.stockCode
  if (!code) return
  const next = bias.value === b ? null : b
  if (next) {
    appConfigService.setPositionBiasForStock(code, next)
  } else {
    appConfigService.clearPositionBiasForStock(code)
  }
  loadPositionBias()
  scheduleUploadBias()
}

// 距今时长文案（依赖共享 ticker `now` 实时刷新）
const elapsedText = computed(() => {
  if (!updatedAt.value) return ''
  const diff = now.value - new Date(updatedAt.value).getTime()
  if (diff < 60000) return '刚刚'
  const min = Math.floor(diff / 60000)
  if (min < 60) return min + '分钟前'
  const hr = Math.floor(min / 60)
  if (hr < 24) return hr + '小时前'
  const day = Math.floor(hr / 24)
  return day + '天前'
})

// 有效性分级：<3天 有效(绿) / 3–15天 需关注(橙) / >15天 已失效(灰)
const validityClass = computed(() => {
  if (!updatedAt.value) return 'bias-unset'
  const day = (now.value - new Date(updatedAt.value).getTime()) / 86400000
  if (day < 3) return 'bias-fresh'
  if (day < 15) return 'bias-aging'
  return 'bias-stale'
})

// 初始化加载当前行持仓倾向
loadPositionBias()

// 监听配置更新事件，重新加载收市买状态 + 持仓倾向（跨设备同步后刷新）
window.addEventListener('appConfigUpdated', () => {
  loadMarketCloseBuyFlag()
  loadPositionBias()
})

// 条件单涨跌幅（缺省0.1%）
const conditionPct = ref(0.1)

// 快捷下单百分比（缺省0.5%）
const DEFAULT_QUICK_ORDER_PCT = 0.5
const quickOrderPct = ref(DEFAULT_QUICK_ORDER_PCT)

// 保存条件单涨跌幅到 localStorage
const saveConditionPct = () => {
  if (props.strategy.id) {
    const key = `conditionPct_${props.strategy.id}`
    localStorage.setItem(key, conditionPct.value.toString())
  }
}

// 加载条件单涨跌幅
const loadConditionPct = () => {
  if (props.strategy.id) {
    const key = `conditionPct_${props.strategy.id}`
    const saved = localStorage.getItem(key)
    if (saved) {
      conditionPct.value = parseFloat(saved) || 0.01
    }
  }
}

// 初始化加载条件单涨跌幅
loadConditionPct()

// 可用的策略模板（从 localStorage 加载）
const availableStrategyTemplates = ref([])

// 加载策略模板
const loadStrategyTemplates = () => {
  try {
    const saved = localStorage.getItem('orderStrategyTemplates')
    if (saved) {
      availableStrategyTemplates.value = JSON.parse(saved)
    }
  } catch (e) {
    console.error('加载策略模板失败:', e)
  }
}

// 组件挂载时加载模板
loadStrategyTemplates()

// 根据趋势获取自动策略名称
const getAutoStrategyName = () => {
  const trend = props.strategy.trendJudgment || 'unset'
  const matched = availableStrategyTemplates.value.filter(t =>
    Array.isArray(t.trendMatches) && t.trendMatches.includes(trend)
  )
  if (matched.length > 0) {
    return matched.map(m => m.name).join(', ')
  }
  return '无匹配'
}

// 更新策略选择
const updateStrategySelection = () => {
  emit('update-strategy-selection', props.strategy, localStrategyName.value)
}

// 获取有效价格：优先使用策略中的 currentPrice，其次使用手动输入
const effectivePrice = computed(() => {
  return props.strategy.currentPrice || manualPrice.value || null
})

// ========== 合并远程策略数据（MQTT list_strategies）到表格列 ==========

// 当前行对应 provider 的远程策略账户类型
const remoteAccountType = computed(() => {
  const at = props.strategy.accountType || 'default';
  return at === 'default' ? 'default' : 'credit';
})

// 获取远程策略数据（统一按 provider 返回）
const getRemoteStrategies = () => {
  const provider = props.strategy.provider || 'founder';
  if (provider === 'pingan') {
    const pa = props.remoteStrategies?.pingan;
    return pa?.strategies || [];
  }
  const acct = remoteAccountType.value;
  const fd = props.remoteStrategies?.founder;
  return fd?.[acct]?.strategies || [];
};

// 远程网格策略（震荡时网格）
const remoteGridData = computed(() => {
  const stock = props.strategy.stockCode;
  if (!stock || !props.remoteStrategies) return [];
  const strategies = getRemoteStrategies();
  return strategies.filter(s =>
    s.stockCode === stock && s.strategyType === 'grid' && s.status === 'running'
  );
})

// ========== 震荡时网格列：悬浮提示网格详情 ==========
const gridTipVisible = ref(false)
const gridTipText = ref('')
const gridTipStyle = ref({ left: '0px', top: '0px' })
const gridTipEl = ref(null)

// 构建网格详情文本（价格区间、网格间距、每格数量、基准价、现价、盈亏等）
const buildGridTipText = (g) => {
  if (g && g.local) {
    const lines = [
      '震荡时网格（本地配置）',
      `网格间距: ${props.strategy.oscillationGridSize ?? '-'} 元`,
      `每格数量: ${props.strategy.oscillationTradeAmount ?? '-'} 股`
    ]
    const price = props.strategy.currentPrice || manualPrice.value
    if (price) lines.push(`当前价: ${price}`)
    lines.push('（远程未运行网格策略，以上为本地设置）')
    return lines.join('\n')
  }
  const lines = [
    `网格策略: ${g.stockName || g.stockCode || '-'}`,
    `状态: ${g.status || '-'}`,
    `网格间距: ${g.gridSpacing ?? '-'} 元`,
    `每格数量: ${g.tradeVolume ?? '-'} 股`
  ]
  if (g.basicPrice != null) lines.push(`基准价: ${g.basicPrice}`)
  if (g.nowPrice != null) lines.push(`现价: ${g.nowPrice}`)
  if (g.priceRange != null) lines.push(`价格区间: ${g.priceRange}`)
  if (g.profit != null) lines.push(`盈亏: ${g.profit}`)
  if (g.netPosition != null) lines.push(`净持仓: ${g.netPosition} 股`)
  if (g.costFunds != null) lines.push(`已用资金: ${g.costFunds}`)
  if (g.expiredTime) lines.push(`过期时间: ${g.expiredTime}`)
  return lines.join('\n')
}

const showGridTip = (g, e) => {
  gridTipText.value = buildGridTipText(g)
  gridTipVisible.value = true
  moveGridTip(e)
  // 首次渲染后用真实尺寸再定位一次，避免底部/右侧超出视口
  nextTick(() => moveGridTip(e))
}

const moveGridTip = (e) => {
  // 偏移避免遮挡光标，并在超出右/下边界时翻转到左/上方
  const offset = 14
  const vw = window.innerWidth
  const vh = window.innerHeight
  const el = gridTipEl.value
  const tw = el ? el.offsetWidth : 260
  const th = el ? el.offsetHeight : 160
  let left = e.clientX + offset
  let top = e.clientY + offset
  if (left + tw > vw) left = e.clientX - offset - tw
  if (top + th > vh) top = e.clientY - offset - th
  if (left < 4) left = 4
  if (top < 4) top = 4
  gridTipStyle.value = { left: left + 'px', top: top + 'px' }
}

const hideGridTip = () => {
  gridTipVisible.value = false
}

// 「势」列 tooltip：跟随鼠标的 fixed 定位弹层（与网格详情弹层同一套避让逻辑）
const moveTrendTip = (e) => {
  const offset = 14
  const vw = window.innerWidth
  const vh = window.innerHeight
  const el = trendTipEl.value
  const tw = el ? el.offsetWidth : 240
  const th = el ? el.offsetHeight : 110
  let left = e.clientX + offset
  let top = e.clientY + offset
  if (left + tw > vw) left = e.clientX - offset - tw
  if (top + th > vh) top = e.clientY - offset - th
  if (left < 4) left = 4
  if (top < 4) top = 4
  trendTipStyle.value = { left: left + 'px', top: top + 'px' }
}

const openTrendTip = (e) => {
  trendTipVisible.value = true
  moveTrendTip(e)
  // 首次渲染后用真实尺寸再定位一次，避免底部/右侧超出视口
  nextTick(() => moveTrendTip(e))
}

const closeTrendTip = () => {
  trendTipVisible.value = false
}

// 远程下跌条件单（下跌减仓）
const remoteDecreaseData = computed(() => {
  const stock = props.strategy.stockCode;
  if (!stock || !props.remoteStrategies) return [];
  const strategies = getRemoteStrategies();
  return strategies.filter(s =>
    s.stockCode === stock && s.strategyType === 'condition'
      && s.side === 'SELL' && s.status === 'running'
  );
})

// 远程上涨条件单（上涨加仓）
const remoteIncreaseData = computed(() => {
  const stock = props.strategy.stockCode;
  if (!stock || !props.remoteStrategies) return [];
  const strategies = getRemoteStrategies();
  return strategies.filter(s =>
    s.stockCode === stock && s.strategyType === 'condition'
      && s.side === 'BUY' && s.status === 'running'
  );
})

// 动态持仓数据（从 MQTT 获取）
// holdingsMap 按 provider:accountType 分组，需要根据策略属性定位到正确的分组
// accountType：策略用 'default'（普通）/ 'credit'（信用），存储时也统一映射为 'default'
const dynamicHolding = computed(() => {
  if (!props.strategy.stockCode || !props.holdingsMap) return null
  const provider = props.strategy.provider || 'founder'
  const accountType = props.strategy.accountType || 'default'
  const key = `${provider}:${accountType}`
  const groupMap = props.holdingsMap.get(key)
  if (!groupMap) return null
  return groupMap.get(props.strategy.stockCode) || null
})

const formatDynamicProfit = (profit) => {
  if (profit == null) return '-'
  const prefix = profit >= 0 ? '+' : ''
  return prefix + profit.toFixed(0)
}

const formatMarketValue = (value) => {
  if (value == null || value === '') return '-'
  const num = typeof value === 'string' ? parseFloat(value.replace(/,/g, '')) : value
  if (isNaN(num)) return '-'
  if (num >= 10000) {
    return (num / 10000).toFixed(1) + '万'
  }
  return num.toFixed(0)
}

// 交易总额 = 量 × 价
const totalTradeAmount = computed(() => {
  const vol = defaultTradeVolume.value ?? getQuarterPosition()
  const price = effectivePrice.value
  if (!vol || !price || price <= 0) return 0
  return vol * price
})

// 格式化金额显示
const formatAmount = (amount) => {
  if (amount >= 10000) {
    return (amount / 10000).toFixed(2) + '万'
  }
  return amount.toFixed(0)
}

// 格式化建议生成时间（显示为 06-16 14:32 格式）
const formatAnalysisTime = (isoString) => {
  if (!isoString) return ''
  const d = new Date(isoString)
  const month = (d.getMonth() + 1).toString().padStart(2, '0')
  const day = d.getDate().toString().padStart(2, '0')
  const hour = d.getHours().toString().padStart(2, '0')
  const minute = d.getMinutes().toString().padStart(2, '0')
  return `${month}-${day} ${hour}:${minute}`
}

const localTrend = ref(props.strategy.trendJudgment || 'unset')

// 快速下单发送状态
const sendingBuy = ref(false)
const sendingSell = ref(false)
const sendingBoth = ref(false)
// 「势」列 tooltip（fixed 定位，跟随鼠标，避免被表格 overflow 裁剪）
const trendTipVisible = ref(false)
const trendTipStyle = ref({ left: '0px', top: '0px' })
const trendTipEl = ref(null)
const showAdxTip = ref(false)

// 高级快捷下单设置
const defaultTradeAmount = ref(26000)  // 缺省下单金额
const defaultTradeVolume = ref(null)   // 缺省下单数量（null表示使用1/4持仓）

// 从策略数据初始化高级设置
if (props.strategy.increaseAmount) {
  defaultTradeVolume.value = parseInt(props.strategy.increaseAmount) || null
}
const sendingAdvancedUpTrendBuy = ref(false)   // 高级快捷上涨买入状态
const sendingAdvancedDownTrendSell = ref(false) // 高级快捷下跌卖出状态

// 根据金额和价格计算数量（向下取整到100的倍数）
const calculateVolumeFromAmount = (amount, price) => {
  if (!price || price <= 0) return null
  const volume = Math.floor(amount / price / 100) * 100
  return volume > 0 ? volume : 100
}

// 计算持仓的1/4，向下取整到100的倍数，最低100股
const getQuarterPosition = () => {
  const netPosition = props.strategy.netPosition || 0
  const quarter = Math.floor(netPosition / 4)
  return Math.max(100, Math.floor(quarter / 100) * 100)
}

// 计算持仓的1/2，向下取整到100的倍数，最低100股
const getHalfPosition = () => {
  const netPosition = props.strategy.netPosition || 0
  const half = Math.floor(netPosition / 2)
  return Math.max(100, Math.floor(half / 100) * 100)
}

// 计算持仓的1/8，向下取整到100的倍数，最低100股
const getEighthPosition = () => {
  const netPosition = props.strategy.netPosition || 0
  const eighth = Math.floor(netPosition / 8)
  return Math.max(100, Math.floor(eighth / 100) * 100)
}

// 计算持仓的全额，向下取整到100的倍数，最低100股
const getFullPosition = () => {
  const netPosition = props.strategy.netPosition || 0
  return Math.max(100, Math.floor(netPosition / 100) * 100)
}

// 快速设置缺省数量为1/8持仓
const setDefaultVolumeEighth = () => {
  defaultTradeVolume.value = getEighthPosition()
}

// 快速设置缺省数量为1/4持仓
const setDefaultVolumeQuarter = () => {
  defaultTradeVolume.value = getQuarterPosition()
}

// 快速设置缺省数量为1/2持仓
const setDefaultVolumeHalf = () => {
  defaultTradeVolume.value = getHalfPosition()
}

// 快速设置缺省数量为全额持仓
const setDefaultVolumeFull = () => {
  defaultTradeVolume.value = getFullPosition()
}

// 获取当前有效的下单数量
const getEffectiveTradeVolume = () => {
  return defaultTradeVolume.value ?? getQuarterPosition()
}

// 获取高级快捷按钮显示的数量（优先使用金额计算，否则使用数量）
const getAdvancedOrderVolume = () => {
  if (effectivePrice.value) {
    const tradeAmount = defaultTradeAmount.value || 26000
    return calculateVolumeFromAmount(tradeAmount, effectivePrice.value)
  }
  return getEffectiveTradeVolume()
}

// 保存高级设置到策略数据
const saveTradeSettings = () => {
  emit('update-trade-settings', props.strategy, {
    increaseAmount: String(defaultTradeVolume.value ?? getQuarterPosition()),
    decreaseAmount: String(defaultTradeVolume.value ?? getQuarterPosition())
  })
}

// 保存条件配置到策略数据
const saveConditionConfig = () => {
  emit('update-condition-config', props.strategy, {
    upTrendBuyPct: upTrendBuyPct.value,
    upTrendSellPct: upTrendSellPct.value,
    downTrendSellPct: downTrendSellPct.value,
    downTrendBuyPct: downTrendBuyPct.value
  })
}

// 默认配置值
const DEFAULT_TRADE_AMOUNT = 26000
const DEFAULT_TRADE_VOLUME = null
const DEFAULT_MANUAL_PRICE = null
const DEFAULT_CONDITION_PCT = 0.01

// 检查是否有自定义配置
const hasCustomConfig = ref(false)

// 更新自定义配置状态
function updateCustomConfigStatus() {
  const isCustom = 
    defaultTradeAmount.value !== DEFAULT_TRADE_AMOUNT ||
    defaultTradeVolume.value !== DEFAULT_TRADE_VOLUME ||
    manualPrice.value !== DEFAULT_MANUAL_PRICE ||
    conditionPct.value !== DEFAULT_CONDITION_PCT
  hasCustomConfig.value = isCustom
}

// 自动保存条件配置到 localStorage（修改时自动保存，使用稳定的 stockCode 作为 key）
const autoSaveConditionConfig = () => {
  if (props.strategy.stockCode) {
    const key = `conditionConfig_${props.strategy.stockCode}`
    const config = {
      defaultTradeAmount: defaultTradeAmount.value,
      defaultTradeVolume: defaultTradeVolume.value,
      manualPrice: manualPrice.value,
      conditionPct: conditionPct.value,
      quickOrderPct: quickOrderPct.value
    }
    localStorage.setItem(key, JSON.stringify(config))
    updateCustomConfigStatus()
    console.log(`[StrategyRow] 条件配置已自动保存: ${props.strategy.name}`, config)
  }
}

// 从 localStorage 加载条件配置（使用稳定的 stockCode 作为 key）
function loadConditionConfigFromStorage() {
  if (props.strategy.stockCode) {
    const key = `conditionConfig_${props.strategy.stockCode}`
    const saved = localStorage.getItem(key)
    if (saved) {
      try {
        const config = JSON.parse(saved)
        defaultTradeAmount.value = config.defaultTradeAmount ?? DEFAULT_TRADE_AMOUNT
        defaultTradeVolume.value = config.defaultTradeVolume ?? DEFAULT_TRADE_VOLUME
        manualPrice.value = config.manualPrice ?? DEFAULT_MANUAL_PRICE
        conditionPct.value = config.conditionPct ?? DEFAULT_CONDITION_PCT
        quickOrderPct.value = config.quickOrderPct ?? DEFAULT_QUICK_ORDER_PCT
        console.log(`[StrategyRow] 条件配置已加载: ${props.strategy.name}`, config)
      } catch (e) {
        console.error('加载条件配置失败:', e)
      }
    }
    updateCustomConfigStatus()
  }
}

// 重置条件配置为默认值
const resetConditionConfig = () => {
  if (confirm('确定要重置条件配置为默认值吗？')) {
    defaultTradeAmount.value = DEFAULT_TRADE_AMOUNT
    defaultTradeVolume.value = DEFAULT_TRADE_VOLUME
    manualPrice.value = DEFAULT_MANUAL_PRICE
    conditionPct.value = DEFAULT_CONDITION_PCT
    quickOrderPct.value = DEFAULT_QUICK_ORDER_PCT
    
    // 清除 localStorage 中保存的配置
    if (props.strategy.stockCode) {
      const key = `conditionConfig_${props.strategy.stockCode}`
      localStorage.removeItem(key)
    }
    
    hasCustomConfig.value = false
    console.log(`[StrategyRow] 条件配置已重置: ${props.strategy.name}`)
  }
}

// 组件挂载时加载保存的条件配置
loadConditionConfigFromStorage()

// 加载按钮计数（如果 props 已准备好）
if (props.strategy?.id) {
  loadButtonCounts()
}

// 监听 props.strategy.id 变化，确保数据加载（不使用 immediate，因为上方已手动调用）
watch(() => props.strategy?.id, (newId, oldId) => {
  console.log(`[StrategyRow] strategy.id 变化: ${oldId} -> ${newId}`)
  loadMarketCloseBuyFlag()
  loadButtonCounts()
  loadConditionConfigFromStorage()
})

// 监听配置变化，自动保存
watch([defaultTradeAmount, defaultTradeVolume, manualPrice, conditionPct, quickOrderPct], () => {
  autoSaveConditionConfig()
}, { deep: true })

// 条件配置：上涨买入（上涨X%买入 + 下跌Y%卖出）
const handleUpTrendBuy = async () => {
  if (!props.strategy.stockCode) {
    alert('股票代码不存在')
    return
  }
  sendingUpTrendBuy.value = true
  const tradeVolume = getEffectiveTradeVolume()
  const buyPct = upTrendBuyPct.value || 0.01
  const sellPct = upTrendSellPct.value || 0.5

  try {
    // 发送上涨买入条件单
    await mqttConditionService.sendBuyOrder({
      stockCode: props.strategy.stockCode,
      stockName: props.strategy.name,
      tradeVolume,
      percentage: buyPct,
      provider: props.strategy.provider === 'pingan' ? 'pingan' : '',
      accountType: getAccountType(),
      side: getBuySide()
    })
    // 发送下跌卖出条件单
    await mqttConditionService.sendSellOrder({
      stockCode: props.strategy.stockCode,
      stockName: props.strategy.name,
      tradeVolume,
      percentage: sellPct,
      provider: props.strategy.provider === 'pingan' ? 'pingan' : '',
      accountType: getAccountType(),
      side: getSellSide()
    })
    console.log(`[条件配置] 上涨买入已发送: ${props.strategy.stockCode}, 上涨${buyPct}%买入 + 下跌${sellPct}%卖出, 数量: ${tradeVolume}`)
  } catch (error) {
    console.error('[条件配置] 上涨买入失败:', error)
    alert('发送失败，请检查MQTT连接')
  } finally {
    sendingUpTrendBuy.value = false
  }
}

// 条件配置：下跌卖出（下跌X%卖出 + 上涨Y%买入）
const handleDownTrendSell = async () => {
  if (!props.strategy.stockCode) {
    alert('股票代码不存在')
    return
  }
  sendingDownTrendSell.value = true
  const tradeVolume = getEffectiveTradeVolume()
  const sellPct = downTrendSellPct.value || 0.01
  const buyPct = downTrendBuyPct.value || 0.5

  try {
    // 发送下跌卖出条件单
    await mqttConditionService.sendSellOrder({
      stockCode: props.strategy.stockCode,
      stockName: props.strategy.name,
      tradeVolume,
      percentage: sellPct,
      provider: props.strategy.provider === 'pingan' ? 'pingan' : '',
      accountType: getAccountType(),
      side: getSellSide()
    })
    // 发送上涨买入条件单
    await mqttConditionService.sendBuyOrder({
      stockCode: props.strategy.stockCode,
      stockName: props.strategy.name,
      tradeVolume,
      percentage: buyPct,
      provider: props.strategy.provider === 'pingan' ? 'pingan' : '',
      accountType: getAccountType(),
      side: getBuySide()
    })
    console.log(`[条件配置] 下跌卖出已发送: ${props.strategy.stockCode}, 下跌${sellPct}%卖出 + 上涨${buyPct}%买入, 数量: ${tradeVolume}`)
  } catch (error) {
    console.error('[条件配置] 下跌卖出失败:', error)
    alert('发送失败，请检查MQTT连接')
  } finally {
    sendingDownTrendSell.value = false
  }
}

// ========== 条件单：6个按钮的处理函数 ==========

// 基于金额：上涨1%买入
const handleConditionAmountBuy = async () => {
  if (!props.strategy.stockCode || !effectivePrice.value) {
    alert('股票代码或价格不存在')
    return
  }
  incrementCount('amountBuy')
  sendingConditionAmountBuy.value = true
  const tradeAmount = defaultTradeAmount.value || 26000
  const tradeVolume = calculateVolumeFromAmount(tradeAmount, effectivePrice.value)
  const pct = conditionPct.value || 0.01

  try {
    await mqttConditionService.sendBuyOrder({
      stockCode: props.strategy.stockCode,
      stockName: props.strategy.name,
      tradeVolume,
      percentage: pct,
      provider: props.strategy.provider === 'pingan' ? 'pingan' : '',
      accountType: getAccountType(),
      side: getBuySide()
    })
    console.log(`[条件单] 额↑买已发送: ${props.strategy.stockCode}, 上涨${pct}%买入, 金额:${tradeAmount}, 数量:${tradeVolume}`)
  } catch (error) {
    console.error('[条件单] 额↑买失败:', error)
    alert('发送失败，请检查MQTT连接')
  } finally {
    sendingConditionAmountBuy.value = false
  }
}

// 基于金额：下跌X%卖出
const handleConditionAmountSell = async () => {
  if (!props.strategy.stockCode || !effectivePrice.value) {
    alert('股票代码或价格不存在')
    return
  }
  incrementCount('amountSell')
  sendingConditionAmountSell.value = true
  const tradeAmount = defaultTradeAmount.value || 26000
  const tradeVolume = calculateVolumeFromAmount(tradeAmount, effectivePrice.value)
  const pct = conditionPct.value || 0.01

  try {
    await mqttConditionService.sendSellOrder({
      stockCode: props.strategy.stockCode,
      stockName: props.strategy.name,
      tradeVolume,
      percentage: pct,
      provider: props.strategy.provider === 'pingan' ? 'pingan' : '',
      accountType: getAccountType(),
      side: getSellSide()
    })
    console.log(`[条件单] 额↓卖已发送: ${props.strategy.stockCode}, 下跌${pct}%卖出, 金额:${tradeAmount}, 数量:${tradeVolume}`)
  } catch (error) {
    console.error('[条件单] 额↓卖失败:', error)
    alert('发送失败，请检查MQTT连接')
  } finally {
    sendingConditionAmountSell.value = false
  }
}

// 基于金额：双向（上涨X%买入 + 下跌X%卖出）
const handleConditionAmountBoth = async () => {
  if (!props.strategy.stockCode || !effectivePrice.value) {
    alert('股票代码或价格不存在')
    return
  }
  incrementCount('amountBoth')
  sendingConditionAmountBoth.value = true
  const tradeAmount = defaultTradeAmount.value || 26000
  const tradeVolume = calculateVolumeFromAmount(tradeAmount, effectivePrice.value)
  const pct = conditionPct.value || 0.01

  try {
    await mqttConditionService.sendBuyOrder({
      stockCode: props.strategy.stockCode,
      stockName: props.strategy.name,
      tradeVolume,
      percentage: pct,
      provider: props.strategy.provider === 'pingan' ? 'pingan' : '',
      accountType: getAccountType(),
      side: getBuySide()
    })
    await mqttConditionService.sendSellOrder({
      stockCode: props.strategy.stockCode,
      stockName: props.strategy.name,
      tradeVolume,
      percentage: pct,
      provider: props.strategy.provider === 'pingan' ? 'pingan' : '',
      accountType: getAccountType(),
      side: getSellSide()
    })
    console.log(`[条件单] 额双向已发送: ${props.strategy.stockCode}, 上涨${pct}%买入+下跌${pct}%卖出, 金额:${tradeAmount}, 数量:${tradeVolume}`)
  } catch (error) {
    console.error('[条件单] 额双向失败:', error)
    alert('发送失败，请检查MQTT连接')
  } finally {
    sendingConditionAmountBoth.value = false
  }
}

// 基于数量：上涨1%买入
const handleConditionVolumeBuy = async () => {
  if (!props.strategy.stockCode) {
    alert('股票代码不存在')
    return
  }
  incrementCount('volumeBuy')
  sendingConditionVolumeBuy.value = true
  const tradeVolume = getEffectiveTradeVolume()
  const pct = conditionPct.value || 0.01

  try {
    await mqttConditionService.sendBuyOrder({
      stockCode: props.strategy.stockCode,
      stockName: props.strategy.name,
      tradeVolume,
      percentage: pct,
      provider: props.strategy.provider === 'pingan' ? 'pingan' : '',
      accountType: getAccountType(),
      side: getBuySide()
    })
    console.log(`[条件单] 量↑买已发送: ${props.strategy.stockCode}, 上涨${pct}%买入, 数量:${tradeVolume}`)
  } catch (error) {
    console.error('[条件单] 量↑买失败:', error)
    alert('发送失败，请检查MQTT连接')
  } finally {
    sendingConditionVolumeBuy.value = false
  }
}

// 基于数量：下跌X%卖出
const handleConditionVolumeSell = async () => {
  if (!props.strategy.stockCode) {
    alert('股票代码不存在')
    return
  }
  incrementCount('volumeSell')
  sendingConditionVolumeSell.value = true
  const tradeVolume = getEffectiveTradeVolume()
  const pct = conditionPct.value || 0.01

  try {
    await mqttConditionService.sendSellOrder({
      stockCode: props.strategy.stockCode,
      stockName: props.strategy.name,
      tradeVolume,
      percentage: pct,
      provider: props.strategy.provider === 'pingan' ? 'pingan' : '',
      accountType: getAccountType(),
      side: getSellSide()
    })
    console.log(`[条件单] 量↓卖已发送: ${props.strategy.stockCode}, 下跌${pct}%卖出, 数量:${tradeVolume}`)
  } catch (error) {
    console.error('[条件单] 量↓卖失败:', error)
    alert('发送失败，请检查MQTT连接')
  } finally {
    sendingConditionVolumeSell.value = false
  }
}

// 基于数量：双向（上涨X%买入 + 下跌X%卖出）
const handleConditionVolumeBoth = async () => {
  if (!props.strategy.stockCode) {
    alert('股票代码不存在')
    return
  }
  incrementCount('volumeBoth')
  sendingConditionVolumeBoth.value = true
  const tradeVolume = getEffectiveTradeVolume()
  const pct = conditionPct.value || 0.01

  try {
    await mqttConditionService.sendBuyOrder({
      stockCode: props.strategy.stockCode,
      stockName: props.strategy.name,
      tradeVolume,
      percentage: pct,
      provider: props.strategy.provider === 'pingan' ? 'pingan' : '',
      accountType: getAccountType(),
      side: getBuySide()
    })
    await mqttConditionService.sendSellOrder({
      stockCode: props.strategy.stockCode,
      stockName: props.strategy.name,
      tradeVolume,
      percentage: pct,
      provider: props.strategy.provider === 'pingan' ? 'pingan' : '',
      accountType: getAccountType(),
      side: getSellSide()
    })
    console.log(`[条件单] 量双向已发送: ${props.strategy.stockCode}, 上涨1%买入+下跌1%卖出, 数量:${tradeVolume}`)
  } catch (error) {
    console.error('[条件单] 量双向失败:', error)
    alert('发送失败，请检查MQTT连接')
  } finally {
    sendingConditionVolumeBoth.value = false
  }
}

// 固定参数一键买入：上涨0.5%买入，金额上限1.2万元（仅买入，向下取整到100股且不超金额）
const sendingQuickBuyFixed = ref(false)
const handleQuickBuyFixed = async () => {
  if (!props.strategy.stockCode || !effectivePrice.value) {
    alert('股票代码或价格不存在')
    return
  }
  incrementCount('quickBuyFixed')
  sendingQuickBuyFixed.value = true
  const tradeAmount = 12000
  const tradeVolume = calculateVolumeFromAmount(tradeAmount, effectivePrice.value)
  const pct = 0.5
  try {
    await mqttConditionService.sendBuyOrder({
      stockCode: props.strategy.stockCode,
      stockName: props.strategy.name,
      tradeVolume,
      percentage: pct,
      provider: props.strategy.provider === 'pingan' ? 'pingan' : '',
      accountType: getAccountType(),
      side: getBuySide()
    })
    console.log(`[固定条件单] 已发送: ${props.strategy.stockCode}, 上涨${pct}%买入, 上限${tradeAmount}元, 数量:${tradeVolume}`)
  } catch (error) {
    console.error('[固定条件单] 失败:', error)
    alert('发送失败，请检查MQTT连接')
  } finally {
    sendingQuickBuyFixed.value = false
  }
}

// 固定参数一键买入：上涨0.01%买入，金额上限6000元（仅买入，向下取整到100股且不超金额）
const sendingQuickBuyFixedSmall = ref(false)
const handleQuickBuyFixedSmall = async () => {
  if (!props.strategy.stockCode || !effectivePrice.value) {
    alert('股票代码或价格不存在')
    return
  }
  incrementCount('quickBuyFixedSmall')
  sendingQuickBuyFixedSmall.value = true
  const tradeAmount = 6000
  const tradeVolume = calculateVolumeFromAmount(tradeAmount, effectivePrice.value)
  const pct = 0.01
  try {
    await mqttConditionService.sendBuyOrder({
      stockCode: props.strategy.stockCode,
      stockName: props.strategy.name,
      tradeVolume,
      percentage: pct,
      provider: props.strategy.provider === 'pingan' ? 'pingan' : '',
      accountType: getAccountType(),
      side: getBuySide()
    })
    console.log(`[固定条件单] 已发送: ${props.strategy.stockCode}, 上涨${pct}%买入, 上限${tradeAmount}元, 数量:${tradeVolume}`)
  } catch (error) {
    console.error('[固定条件单] 失败:', error)
    alert('发送失败，请检查MQTT连接')
  } finally {
    sendingQuickBuyFixedSmall.value = false
  }
}

// 收市买入：切换标记状态，并设置定时任务
const handleMarketCloseBuy = async () => {
  if (!props.strategy.stockCode) {
    alert('股票代码不存在')
    return
  }

  // 如果已经有标记，则取消
  if (hasMarketCloseBuyFlag.value) {
    appConfigService.clearAllMarketCloseConfigsForStock(props.strategy.stockCode)
    hasMarketCloseBuyFlag.value = false
    marketCloseBuyTime.value = ''
    isMarketCloseBuyToday.value = false
    console.log(`[收市买入] 已取消: ${props.strategy.stockCode}`)
    return
  }

  incrementCount('marketCloseBuy')
  sendingMarketCloseBuy.value = true

  try {
    // 计算交易数量（使用默认数量或1/4持仓）
    const tradeVolume = getEffectiveTradeVolume()

    // 保存收市买入配置（使用当前策略的账户信息）
    const config = {
      stockCode: props.strategy.stockCode,
      stockName: props.strategy.name,
      tradeVolume: tradeVolume,
      percentage: 0.1,  // 上涨0.1%
      provider: props.strategy.provider === 'pingan' ? 'pingan' : '',
      accountType: getAccountType(),
      side: getBuySide(),
      createdAt: new Date().toISOString()
    }

    // 使用稳定的 key 保存配置
    appConfigService.setMarketCloseBuyForStrategy(
      props.strategy.id,
      config,
      props.strategy.stockCode,
      config.accountType,
      config.provider
    )

    hasMarketCloseBuyFlag.value = true
    // 立即更新时间显示
    const cstNow = new Date(new Date().toLocaleString('en-US', { timeZone: 'Asia/Shanghai' }))
    marketCloseBuyTime.value = cstNow.toLocaleString('zh-CN', {
      timeZone: 'Asia/Shanghai',
      year: 'numeric',
      month: '2-digit',
      day: '2-digit',
      hour: '2-digit',
      minute: '2-digit'
    })
    isMarketCloseBuyToday.value = true
    console.log(`[收市买入] 已设置: ${props.strategy.stockCode}, 账户:${config.accountType}, 券商:${config.provider || '同花顺'}, 数量:${tradeVolume}`)

    // 检查当前时间是否接近2:45，如果是则立即执行
    const now = new Date()
    const hours = now.getHours()
    const minutes = now.getMinutes()

    // 如果在2:45-2:50之间，立即执行
    if (hours === 14 && minutes >= 45 && minutes <= 50) {
      await executeMarketCloseBuy(config)
    }
  } catch (error) {
    console.error('[收市买入] 设置失败:', error)
    alert('设置失败')
  } finally {
    sendingMarketCloseBuy.value = false
  }
}

// 执行收市买入条件单
const executeMarketCloseBuy = async (config) => {
  try {
    await mqttConditionService.sendBuyOrder({
      stockCode: config.stockCode,
      stockName: config.stockName,
      tradeVolume: config.tradeVolume,
      percentage: config.percentage,
      provider: config.provider,
      accountType: config.accountType,
      side: config.side
    })
    console.log(`[收市买入] 条件单已发送: ${config.stockCode}, 上涨0.1%买入, 账户:${config.accountType}, 数量:${config.tradeVolume}`)
  } catch (error) {
    console.error('[收市买入] 发送失败:', error)
  }
}

// 收市卖出：切换标记状态
const handleMarketCloseSell = async () => {
  if (!props.strategy.stockCode) {
    alert('股票代码不存在')
    return
  }

  // 如果已经有标记，则取消
  if (hasMarketCloseSellFlag.value) {
    appConfigService.clearAllMarketCloseSellConfigsForStock(props.strategy.stockCode)
    hasMarketCloseSellFlag.value = false
    marketCloseSellTime.value = ''
    isMarketCloseSellToday.value = false
    console.log(`[收市卖出] 已取消: ${props.strategy.stockCode}`)
    return
  }

  incrementCount('marketCloseSell')
  sendingMarketCloseSell.value = true

  try {
    // 计算交易数量（使用默认数量或1/4持仓）
    const tradeVolume = getEffectiveTradeVolume()

    // 保存收市卖出配置
    const config = {
      stockCode: props.strategy.stockCode,
      stockName: props.strategy.name,
      tradeVolume: tradeVolume,
      percentage: 0.1,  // 下跌0.1%
      provider: props.strategy.provider === 'pingan' ? 'pingan' : '',
      accountType: getAccountType(),
      side: getSellSide(),
      createdAt: new Date().toISOString()
    }

    // 使用稳定的 key 保存配置
    appConfigService.setMarketCloseSellForStrategy(
      props.strategy.id,
      config,
      props.strategy.stockCode,
      config.accountType,
      config.provider
    )

    hasMarketCloseSellFlag.value = true
    // 立即更新时间显示
    const cstNow = new Date(new Date().toLocaleString('en-US', { timeZone: 'Asia/Shanghai' }))
    marketCloseSellTime.value = cstNow.toLocaleString('zh-CN', {
      timeZone: 'Asia/Shanghai',
      year: 'numeric',
      month: '2-digit',
      day: '2-digit',
      hour: '2-digit',
      minute: '2-digit'
    })
    isMarketCloseSellToday.value = true
    console.log(`[收市卖出] 已设置: ${props.strategy.stockCode}, 账户:${config.accountType}, 券商:${config.provider || '同花顺'}, 数量:${tradeVolume}`)

    // 检查当前时间是否接近2:45，如果是则立即执行
    const now = new Date()
    const hours = now.getHours()
    const minutes = now.getMinutes()

    // 如果在2:45-2:50之间，立即执行
    if (hours === 14 && minutes >= 45 && minutes <= 50) {
      await executeMarketCloseSell(config)
    }
  } catch (error) {
    console.error('[收市卖出] 设置失败:', error)
    alert('设置失败')
  } finally {
    sendingMarketCloseSell.value = false
  }
}

// 执行收市卖出条件单
const executeMarketCloseSell = async (config) => {
  try {
    await mqttConditionService.sendSellOrder({
      stockCode: config.stockCode,
      stockName: config.stockName,
      tradeVolume: config.tradeVolume,
      percentage: config.percentage,
      provider: config.provider,
      accountType: config.accountType,
      side: config.side
    })
    console.log(`[收市卖出] 条件单已发送: ${config.stockCode}, 下跌0.1%卖出, 账户:${config.accountType}, 数量:${config.tradeVolume}`)
  } catch (error) {
    console.error('[收市卖出] 发送失败:', error)
  }
}

// 获取趋势图标
const getTrendIcon = (trend) => {
  const icons = {
    'trend_up': '↑',
    'trend_down': '↓',
    'trend_breakdown': '⇓',
    'trend_oscillation': '↔',
    'trend_pullback': '↘',
    'trend_unknown': '?',
    'high_volatility': '⚡',
    'medium_volatility': '∼',
    'low_volatility': '─',
    'unset': '·'
  }
  return icons[trend] || '·'
}

// 获取趋势图标样式类
const getTrendIconClass = (trend) => {
  const classes = {
    'trend_up': 'trend-up',
    'trend_down': 'trend-down',
    'trend_breakdown': 'trend-breakdown',
    'trend_oscillation': 'trend-oscillation',
    'trend_pullback': 'trend-pullback',
    'trend_unknown': 'trend-unknown',
    'high_volatility': 'trend-high-vol',
    'medium_volatility': 'trend-medium-vol',
    'low_volatility': 'trend-low-vol',
    'unset': 'trend-unset'
  }
  return classes[trend] || 'trend-unset'
}

// 获取趋势提示文本
const getTrendTooltip = (trend) => {
  const tooltips = {
    'trend_up': '上涨趋势',
    'trend_down': '下跌趋势',
    'trend_breakdown': '下跌破位',
    'trend_oscillation': '震荡趋势',
    'trend_pullback': '回踩趋势',
    'trend_unknown': '未知趋势',
    'high_volatility': '高波动率',
    'medium_volatility': '中等波动率',
    'low_volatility': '低波动率',
    'unset': '未设置'
  }
  return tooltips[trend] || '未设置'
}

// 格式化趋势更新时间戳为「今天/昨天/X天前/日期」（与 vue-dialog-userscript 保持一致）
const formatTrendTimestamp = (updateTime) => {
  if (!updateTime) return ''
  const t = new Date(updateTime)
  if (isNaN(t.getTime())) return ''
  const now = new Date()
  const today = new Date(now.getFullYear(), now.getMonth(), now.getDate())
  const updateDate = new Date(t.getFullYear(), t.getMonth(), t.getDate())
  const daysDiff = Math.floor((today - updateDate) / (1000 * 60 * 60 * 24))
  if (daysDiff === 0) return '今天'
  if (daysDiff === 1) return '昨天'
  if (daysDiff <= 30) return `${daysDiff}天前`
  return t.toLocaleDateString('zh-CN', { month: 'short', day: 'numeric' })
}

// 趋势时间戳「陈旧程度」颜色类（仅作用于时间戳，不覆盖趋势方向颜色）
const getTrendAgeClass = (updateTime) => {
  if (!updateTime) return ''
  const t = new Date(updateTime)
  if (isNaN(t.getTime())) return ''
  const now = new Date()
  const daysDiff = Math.floor((now - t) / (1000 * 60 * 60 * 24))
  if (daysDiff <= 1) return 'trend-fresh'
  if (daysDiff <= 7) return 'trend-recent'
  if (daysDiff <= 30) return 'trend-old'
  return 'trend-stale'
}

// 自动生成趋势的有效更新时间（自动优先，回退手动）
const trendUpdatedAt = computed(() =>
  props.strategy.autoTrendJudgmentUpdatedAt || props.strategy.trendJudgmentUpdatedAt || null
)

// ===== 「势」列 tooltip：趋势方向 + 来源 + 更新时间 + 已持续时长 =====
// trendUpdatedAt 记录的是该趋势被写入的时间，可近似当作这一轮趋势的起点，
// 所以 now - trendUpdatedAt 就是趋势已持续时长（与「自动生成趋势」列的「X天前」口径一致）。
const trendStartMs = computed(() => {
  const raw = trendUpdatedAt.value
  if (!raw) return null
  const ms = new Date(raw).getTime()
  return Number.isNaN(ms) ? null : ms
})

// 趋势来源：自动趋势的时间戳存在即视为自动，否则回退手动判断
const trendSourceLabel = computed(() => {
  if (props.strategy.autoTrendJudgmentUpdatedAt) return '自动趋势'
  if (props.strategy.trendJudgmentUpdatedAt) return '手动判断'
  return ''
})

const trendUpdatedAtFull = computed(() => {
  if (!trendStartMs.value) return ''
  return new Date(trendStartMs.value).toLocaleString('zh-CN', { hour12: false })
})

// 已持续时长：1 小时内按分钟，2 天内按小时，更久按 X天Y小时
const formatElapsedSince = (ms) => {
  if (ms == null) return ''
  const diff = Math.max(0, now.value - ms)
  const minute = 60 * 1000
  const hour = 60 * minute
  const day = 24 * hour
  if (diff < hour) return `${Math.max(1, Math.round(diff / minute))}分钟`
  if (diff < 2 * day) {
    const h = Math.floor(diff / hour)
    const m = Math.floor((diff % hour) / minute)
    return m > 0 ? `${h}小时${m}分` : `${h}小时`
  }
  const d = Math.floor(diff / day)
  const h = Math.floor((diff % day) / hour)
  return h > 0 ? `${d}天${h}小时` : `${d}天`
}

// 波动率字段在趋势文件里是小数（0.021），展示时转成百分比
const formatVolatility = (value) => {
  if (value == null || value === '') return ''
  const num = Number(value)
  if (!Number.isFinite(num)) return ''
  const pct = Math.abs(num) <= 1 ? num * 100 : num
  return `${pct.toFixed(2)}%`
}

const trendTooltipText = computed(() => {
  const trendLabel = getTrendTooltip(localTrend.value)
  const lines = [`趋势: ${trendLabel}（${trendSourceLabel.value || '无来源信息'}）`]
  if (trendStartMs.value) {
    lines.push(`更新时间: ${trendUpdatedAtFull.value}（${formatTrendTimestamp(trendUpdatedAt.value)}）`)
    lines.push(`已持续: ${formatElapsedSince(trendStartMs.value)}`)
  } else {
    lines.push('更新时间: 未记录（趋势文件未提供时间戳）')
    lines.push('已持续: 未知')
  }
  if (props.strategy.adx != null) {
    lines.push(`ADX: ${Number(props.strategy.adx).toFixed(1)}（${getAdxHint(props.strategy.adx)}）`)
  }
  const vol5 = formatVolatility(props.strategy.volatility5d)
  if (vol5) lines.push(`5日波动率: ${vol5}`)
  return lines.join('\n')
})

// 「自动生成趋势」列时间戳的 title：补充已持续时长
const trendTimestampTitle = computed(() => {
  const base = `趋势更新时间: ${trendUpdatedAtFull.value || trendUpdatedAt.value || '未知'}`
  const elapsed = formatElapsedSince(trendStartMs.value)
  return elapsed ? `${base}（已持续 ${elapsed}）` : base
})

// ADX 趋势强度分级（依据 my-data 文档 trendStrengthMetrics.adx）
// <20 震荡, 20–25 趋势初现, 25–50 强趋势, >50 极强趋势
const getAdxHint = (adx) => {
  if (adx == null) return '数据不足'
  if (adx < 20) return '震荡'
  if (adx < 25) return '趋势初现'
  if (adx <= 50) return '强趋势'
  return '极强趋势'
}

// ADX 趋势提示详情
const getAdxTooltip = (adx) => {
  if (adx == null) return '数据不足：趋势文件未提供 ADX 值'
  if (adx < 20) return '震荡行情：趋势不明显，建议以网格策略为主'
  if (adx < 25) return '趋势初现：方向开始清晰，但仍较弱'
  if (adx <= 50) return '强趋势：趋势明显，可顺势而为'
  return '极强趋势：趋势非常强劲，注意顺势持仓'
}

// ADX 颜色样式类
const getAdxClass = (adx) => {
  if (adx == null) return 'adx-none'
  if (adx < 20) return 'adx-oscillation'
  if (adx < 25) return 'adx-emerging'
  if (adx <= 50) return 'adx-strong'
  return 'adx-extreme'
}

// 获取账户类型
const getAccountType = () => {
  if (props.strategy.provider === 'pingan' || props.strategy.provider === 'founder') {
    return 'default'
  }
  return props.strategy.accountType === 'credit' ? 'credit' : 'default'
}

// 获取券商 provider
const getProvider = () => {
  // 只返回已知的券商代码，其他返回空字符串
  if (props.strategy.provider === 'pingan' || props.strategy.provider === 'founder') {
    return props.strategy.provider
  }
  return ''
}

// 判断是否为手动设置的策略
// 只有当用户在策略编辑器中明确修改过策略时才标记为手动
const isManualStrategy = (strategy) => {
  return !!strategy.isManuallyEdited
}

// 构建包含 defaultTradeAmount 的策略对象
const buildStrategyWithAmount = () => {
  return {
    ...props.strategy,
    defaultTradeAmount: defaultTradeAmount.value || 26000
  }
}

// 执行策略脚本（按量）
const executeStrategyScript = () => {
  incrementCount('strategyVolume')
  emit('execute-strategy', buildStrategyWithAmount())
}

// 执行策略脚本（按额）
const executeStrategyByAmount = () => {
  incrementCount('strategyAmount')
  emit('execute-strategy-by-amount', buildStrategyWithAmount())
}

// 自动上涨条件单（按量）- 只生成买入
const executeStrategyBuyOnly = () => {
  incrementCount('strategyBuyOnlyVolume')
  emit('execute-strategy-buy-only', buildStrategyWithAmount())
}

// 自动上涨条件单（按额）- 只生成买入
const executeStrategyBuyOnlyByAmount = () => {
  incrementCount('strategyBuyOnlyAmount')
  emit('execute-strategy-buy-only-by-amount', buildStrategyWithAmount())
}

// 自动下跌条件单（按量）- 只生成卖出
const executeStrategySellOnly = () => {
  incrementCount('strategySellOnlyVolume')
  emit('execute-strategy-sell-only', buildStrategyWithAmount())
}

// 自动下跌条件单（按额）- 只生成卖出
const executeStrategySellOnlyByAmount = () => {
  incrementCount('strategySellOnlyAmount')
  emit('execute-strategy-sell-only-by-amount', buildStrategyWithAmount())
}

// 获取策略类型标签
const getStrategyTypeLabel = (strategy) => {
  // 如果是手动设置，显示"手动策略"
  if (isManualStrategy(strategy)) {
    return '手动策略'
  }

  // 如果是缺省策略，显示缺省策略名称
  if (strategy.isDefaultStrategy && strategy.defaultStrategyName) {
    return strategy.defaultStrategyName
  }

  // 否则根据趋势自动生成策略名称
  const trend = strategy.trendJudgment || 'unset'
  const trendMap = {
    'unset': '默认策略',
    'trend_unknown': '默认策略',
    'trend_up': '趋势跟随',
    'trend_down': '趋势跟随',
    'trend_breakdown': '破位止损',
    'trend_oscillation': '网格策略',
    'trend_pullback': '回踩买入',
    'high_volatility': '高波策略',
    'medium_volatility': '中波策略',
    'low_volatility': '低波策略'
  }
  return trendMap[trend] || '默认策略'
}

// 获取策略类型样式类
const getStrategyTypeClass = (strategy) => {
  if (isManualStrategy(strategy)) {
    return 'manual'
  }

  const trend = strategy.trendJudgment || 'unset'
  const classMap = {
    'unset': 'default',
    'trend_unknown': 'default',
    'trend_up': 'trend-up',
    'trend_down': 'trend-down',
    'trend_breakdown': 'breakdown',
    'trend_oscillation': 'oscillation',
    'trend_pullback': 'pullback',
    'high_volatility': 'high-vol',
    'medium_volatility': 'medium-vol',
    'low_volatility': 'low-vol'
  }
  return classMap[trend] || 'default'
}

// 计算下单数量：持仓的1/4，向下取整到100的倍数
const calculateTradeVolume = (netPosition) => {
  if (!netPosition || netPosition < 100) return 100
  const quarter = Math.floor(netPosition / 4)
  return Math.floor(quarter / 100) * 100  // 向下取整到100的倍数
}

// 获取下单 side 参数（不使用融资时传入）
const getBuySide = () => {
  const side = props.useMarginTrade ? undefined : 'COLLABUY'
  console.log(`[调试] getBuySide: useMarginTrade=${props.useMarginTrade}, side=${side}`)
  return side
}

const getSellSide = () => {
  const side = props.useMarginTrade ? undefined : 'COLLASELL'
  console.log(`[调试] getSellSide: useMarginTrade=${props.useMarginTrade}, side=${side}`)
  return side
}

// 上涨买入
const handleQuickBuy = async () => {
  if (!props.strategy.stockCode) return
  incrementCount('quickBuy')
  sendingBuy.value = true
  const tradeVolume = getEffectiveTradeVolume()
  const pct = quickOrderPct.value || 0.5
  
  try {
    await mqttConditionService.sendBuyOrder({
      stockCode: props.strategy.stockCode,
      stockName: props.strategy.name,
      tradeVolume,
      percentage: pct,
      provider: props.strategy.provider === 'pingan' ? 'pingan' : '',
      accountType: getAccountType(),
      side: getBuySide()
    })
    console.log(`[快速下单] 上涨${pct}%买入已发送: ${props.strategy.stockCode}, 数量: ${tradeVolume}`)
  } catch (error) {
    console.error('[快速下单] 买入失败:', error)
    alert('发送失败，请检查MQTT连接')
  } finally {
    sendingBuy.value = false
  }
}

// 下跌卖出
const handleQuickSell = async () => {
  if (!props.strategy.stockCode) return
  incrementCount('quickSell')
  sendingSell.value = true
  const tradeVolume = getEffectiveTradeVolume()
  const pct = quickOrderPct.value || 0.5
  
  try {
    await mqttConditionService.sendSellOrder({
      stockCode: props.strategy.stockCode,
      stockName: props.strategy.name,
      tradeVolume,
      percentage: pct,
      provider: props.strategy.provider === 'pingan' ? 'pingan' : '',
      accountType: getAccountType(),
      side: getSellSide()
    })
    console.log(`[快速下单] 下跌${pct}%卖出已发送: ${props.strategy.stockCode}, 数量: ${tradeVolume}`)
  } catch (error) {
    console.error('[快速下单] 卖出失败:', error)
    alert('发送失败，请检查MQTT连接')
  } finally {
    sendingSell.value = false
  }
}

// 双向下单
const handleQuickBoth = async () => {
  if (!props.strategy.stockCode) return
  incrementCount('quickBoth')
  sendingBoth.value = true
  const tradeVolume = getEffectiveTradeVolume()
  const pct = quickOrderPct.value || 0.5
  
  try {
    await mqttConditionService.sendBothOrders({
      stockCode: props.strategy.stockCode,
      stockName: props.strategy.name,
      tradeVolume,
      percentage: pct,
      provider: props.strategy.provider === 'pingan' ? 'pingan' : '',
      accountType: getAccountType()
    })
    console.log(`[快速下单] 双向条件单已发送: ${props.strategy.stockCode}, 数量: ${tradeVolume}`)
  } catch (error) {
    console.error('[快速下单] 双向下单失败:', error)
    alert('发送失败，请检查MQTT连接')
  } finally {
    sendingBoth.value = false
  }
}

// 高级快捷上涨买入：发送上涨买入 + 下跌止盈止损（使用高级设置的百分比）
const handleAdvancedUpTrendBuy = async () => {
  if (!props.strategy.stockCode || !effectivePrice.value) {
    if (!effectivePrice.value) alert('请先在设置中输入价格')
    return
  }
  sendingAdvancedUpTrendBuy.value = true
  const tradeAmount = defaultTradeAmount.value || 26000
  const tradeVolume = calculateVolumeFromAmount(tradeAmount, effectivePrice.value)
  const buyPct = upTrendBuyPct.value || 0.5  // 使用条件配置的上涨买入百分比
  const sellPct = upTrendSellPct.value || 0.5  // 使用条件配置的下跌卖出百分比

  try {
    // 发送上涨买入条件单
    await mqttConditionService.sendBuyOrder({
      stockCode: props.strategy.stockCode,
      stockName: props.strategy.name,
      tradeVolume,
      percentage: buyPct,
      provider: props.strategy.provider === 'pingan' ? 'pingan' : '',
      accountType: getAccountType(),
      side: getBuySide()
    })
    // 发送下跌卖出条件单（止盈止损）
    await mqttConditionService.sendSellOrder({
      stockCode: props.strategy.stockCode,
      stockName: props.strategy.name,
      tradeVolume,
      percentage: sellPct,
      provider: props.strategy.provider === 'pingan' ? 'pingan' : '',
      accountType: getAccountType(),
      side: getSellSide()
    })
    console.log(`[高级快捷] 上涨买入已发送: ${props.strategy.stockCode}, 上涨${buyPct}%买入 + 下跌${sellPct}%卖出, 金额: ${tradeAmount}, 数量: ${tradeVolume}`)
  } catch (error) {
    console.error('[高级快捷] 上涨买入失败:', error)
    alert('发送失败，请检查MQTT连接')
  } finally {
    sendingAdvancedUpTrendBuy.value = false
  }
}

// 高级快捷下跌卖出：发送下跌卖出 + 上涨抄底（使用高级设置的百分比）
const handleAdvancedDownTrendSell = async () => {
  if (!props.strategy.stockCode || !effectivePrice.value) {
    if (!effectivePrice.value) alert('请先在设置中输入价格')
    return
  }
  sendingAdvancedDownTrendSell.value = true
  const tradeAmount = defaultTradeAmount.value || 26000
  const tradeVolume = calculateVolumeFromAmount(tradeAmount, effectivePrice.value)
  const sellPct = downTrendSellPct.value || 0.5  // 使用条件配置的下跌卖出百分比
  const buyPct = downTrendBuyPct.value || 0.5  // 使用条件配置的上涨买入百分比

  try {
    // 发送下跌卖出条件单
    await mqttConditionService.sendSellOrder({
      stockCode: props.strategy.stockCode,
      stockName: props.strategy.name,
      tradeVolume,
      percentage: sellPct,
      provider: props.strategy.provider === 'pingan' ? 'pingan' : '',
      accountType: getAccountType(),
      side: getSellSide()
    })
    // 发送上涨买入条件单（抄底）
    await mqttConditionService.sendBuyOrder({
      stockCode: props.strategy.stockCode,
      stockName: props.strategy.name,
      tradeVolume,
      percentage: buyPct,
      provider: props.strategy.provider === 'pingan' ? 'pingan' : '',
      accountType: getAccountType(),
      side: getBuySide()
    })
    console.log(`[高级快捷] 下跌卖出已发送: ${props.strategy.stockCode}, 下跌${sellPct}%卖出 + 上涨${buyPct}%买入, 金额: ${tradeAmount}, 数量: ${tradeVolume}`)
  } catch (error) {
    console.error('[高级快捷] 下跌卖出失败:', error)
    alert('发送失败，请检查MQTT连接')
  } finally {
    sendingAdvancedDownTrendSell.value = false
  }
}

// 【调试】监控 decreasePercentage 的值
console.log(`[调试-StrategyRow] 渲染策略: ${props.strategy.name}(${props.strategy.stockCode}), decreasePercentage=${props.strategy.decreasePercentage}, 类型=${typeof props.strategy.decreasePercentage}, accountType=${props.strategy.accountType}, isMarginAccount=${props.strategy.isMarginAccount}, provider=${props.strategy.provider}`);

watch(() => props.strategy.trendJudgment, (newVal) => {
  localTrend.value = newVal || 'unset'
})

const updateTrend = () => {
  emit('update-trend', localTrend.value)
}

// 监听收市买入执行事件
const handleMarketCloseBuyExecuted = (event) => {
  if (event.detail && event.detail.strategyId === props.strategy.id) {
    // 重新加载标记状态
    loadMarketCloseBuyFlag()
  }
}

// 处理收市买清理事件
const handleMarketCloseBuyCleaned = () => {
  loadMarketCloseBuyFlag()
}

// 处理收市卖执行事件
const handleMarketCloseSellExecuted = (event) => {
  if (event.detail && event.detail.strategyId === props.strategy.id) {
    loadMarketCloseSellFlag()
  }
}

// 处理收市卖清理事件
const handleMarketCloseSellCleaned = () => {
  loadMarketCloseSellFlag()
}

onMounted(() => {
  window.addEventListener('marketCloseBuyExecuted', handleMarketCloseBuyExecuted)
  window.addEventListener('marketCloseBuyCleaned', handleMarketCloseBuyCleaned)
  window.addEventListener('marketCloseSellExecuted', handleMarketCloseSellExecuted)
  window.addEventListener('marketCloseSellCleaned', handleMarketCloseSellCleaned)
  // 确保收市买/卖状态已加载（防止 props 在 script setup 时未准备好）
  loadMarketCloseBuyFlag()
  loadMarketCloseSellFlag()
  // 组件挂载时加载按钮计数（解决过滤后计数消失的问题）
  loadButtonCounts()
  console.log(`[StrategyRow] onMounted: 收市买状态 = ${hasMarketCloseBuyFlag.value}, 收市卖状态 = ${hasMarketCloseSellFlag.value}, strategy.id = ${props.strategy?.id}`)
})

onUnmounted(() => {
  window.removeEventListener('marketCloseBuyExecuted', handleMarketCloseBuyExecuted)
  window.removeEventListener('marketCloseBuyCleaned', handleMarketCloseBuyCleaned)
  window.removeEventListener('marketCloseSellExecuted', handleMarketCloseSellExecuted)
  window.removeEventListener('marketCloseSellCleaned', handleMarketCloseSellCleaned)
})

const getProfitLossClass = (value) => {
  if (!value) return ''
  const num = parseFloat(value)
  return num >= 0 ? 'positive' : 'negative'
}

const getChangeClass = (value) => {
  if (!value) return ''
  const num = parseFloat(value)
  return num >= 0 ? 'positive' : 'negative'
}

// 根据下跌百分比返回颜色类，跌幅越大越绿（下跌是机会，用绿色表示）
const getDecreaseColorClass = (value) => {
  if (!value) return ''
  const num = parseFloat(value)
  if (num >= 20) return 'decrease-severe'      // 跌幅≥20%：深绿
  if (num >= 10) return 'decrease-heavy'       // 跌幅≥10%：绿
  if (num >= 5) return 'decrease-moderate'     // 跌幅≥5%：浅绿
  return 'decrease-light'                      // 跌幅<5%：白色
}

const getTrendClass = (trend) => {
  const trendColors = {
    trend_up: 'trend-up',
    trend_down: 'trend-down',
    trend_breakdown: 'trend-breakdown',
    trend_oscillation: 'trend-oscillation',
    trend_pullback: 'trend-pullback',
    trend_unknown: 'trend-unknown',
    high_volatility: 'trend-high-volatility',
    medium_volatility: 'trend-medium-volatility',
    low_volatility: 'trend-low-volatility',
    unset: 'trend-unset'
  }
  return trendColors[trend] || 'trend-unset'
}
</script>

<style scoped>
.strategy-row {
  transition: background-color 0.2s;
}

/* 上一次卖出成交价（含条件单与网格单） */
.last-sell-price-cell {
  text-align: right;
  cursor: help;
}
.last-sell-price {
  color: #ffd166;
  font-weight: bold;
  font-variant-numeric: tabular-nums;
}
.last-sell-empty {
  color: rgba(255, 255, 255, 0.45);
}
/* 卖出价 + 成交时间竖向排布，与「自动生成趋势」列的时间戳一致 */
.last-sell-container {
  display: flex;
  flex-direction: column;
  align-items: flex-end;
  gap: 2px;
}

/* 趋势容器：竖向排布 select + 时间戳，与 vue-dialog-userscript 对齐 */
.trend-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 2px;
  position: relative;
}

/* 趋势时间戳（趋势已更新/开始的相对天数） */
.trend-timestamp {
  font-size: 10px;
  padding: 1px 4px;
  border-radius: 2px;
  font-weight: bold;
  cursor: help;
  line-height: 1.2;
}

/* 根据时间久远程度的颜色标注（仅作用于时间戳，不覆盖趋势方向颜色） */
.trend-timestamp.trend-fresh {
  color: #1a7f37;
  background-color: rgba(26, 127, 55, 0.15);
}

.trend-timestamp.trend-recent {
  color: #0d6efd;
  background-color: rgba(13, 110, 253, 0.15);
}

.trend-timestamp.trend-old {
  color: #fd7e14;
  background-color: rgba(253, 126, 20, 0.15);
}

.trend-timestamp.trend-stale {
  color: #dc3545;
  background-color: rgba(220, 53, 69, 0.15);
}

.strategy-row:hover {
  background-color: rgba(255, 255, 255, 0.05);
}

.strategy-row td {
  padding: 8px 12px;
  border-bottom: 1px solid rgba(255, 255, 255, 0.1);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.name-cell {
  font-weight: bold;
  width: 160px;
  min-width: 160px;
  max-width: 160px;
  padding: 8px 4px !important;
}

.name-cell-inner {
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
  max-width: 152px;
}

.market-value-cell {
  width: 88px;
  max-width: 88px;
  text-align: right;
}

.quantity-cell {
  width: 88px;
  max-width: 88px;
  text-align: right;
}

.dynamic-holdings-cell {
  width: 90px;
  min-width: 90px;
  text-align: center;
  font-size: 11px;
}

.holding-info {
  display: flex;
  flex-direction: column;
  gap: 2px;
}

.holding-quantity {
  font-weight: 600;
  color: rgba(255, 255, 255, 0.9);
}

.holding-bottom {
  display: flex;
  gap: 4px;
  justify-content: center;
}

.holding-profit {
  font-size: 10px;
}

.holding-value {
  font-size: 10px;
  color: rgba(255, 255, 255, 0.7);
}

.text-profit {
  color: #ff6b6b;
}

.text-loss {
  color: #51cf66;
}

.no-holding {
  color: rgba(255, 255, 255, 0.3);
}

.decrease-pct-cell {
  width: 3ch;
  min-width: 3ch;
  text-align: right;
}

.trend-icon-cell {
  width: 1.5ch;
  min-width: 1.5ch;
  text-align: center;
  padding: 8px 4px;
  position: relative;
}

.trend-icon {
  font-size: 14px;
  font-weight: bold;
  cursor: help;
}

/* ADX 等单元格共用的绝对定位小提示（「势」列已改用下面的 .trend-detail-tip） */
.trend-tip {
  position: absolute;
  top: 100%;
  left: 50%;
  transform: translateX(-50%);
  background-color: rgba(0, 0, 0, 0.85);
  color: white;
  font-size: 12px;
  font-weight: normal;
  padding: 4px 8px;
  border-radius: 4px;
  white-space: nowrap;
  z-index: 100;
  cursor: pointer;
  pointer-events: auto;
}

/* 「势」列 tooltip（Teleport 到 body，fixed 定位，跟着鼠标走；多行明细） */
.trend-detail-tip {
  position: fixed;
  z-index: 9999;
  max-width: 260px;
  background-color: rgba(0, 0, 0, 0.9);
  color: #fff;
  font-size: 12px;
  line-height: 1.6;
  padding: 8px 10px;
  border-radius: 6px;
  border: 1px solid rgba(255, 255, 255, 0.2);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.4);
  white-space: pre-line;
  pointer-events: none;
}

/* 网格详情悬浮提示（Teleport 到 body，fixed 定位避免被表格裁剪） */
.grid-detail-tip {
  position: fixed;
  z-index: 9999;
  max-width: 320px;
  background-color: rgba(0, 0, 0, 0.9);
  color: #fff;
  font-size: 12px;
  line-height: 1.6;
  padding: 8px 10px;
  border-radius: 6px;
  border: 1px solid rgba(255, 255, 255, 0.2);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.4);
  white-space: pre-line;
  pointer-events: none;
}

.trend-icon.trend-up { color: #dc3545; }
.trend-icon.trend-down { color: #28a745; }
.trend-icon.trend-breakdown { color: #dc3545; }
.trend-icon.trend-oscillation { color: #ffc107; }
.trend-icon.trend-pullback { color: #17a2b8; }
.trend-icon.trend-unknown { color: #6c757d; }
.trend-icon.trend-high-vol { color: #fd7e14; }
.trend-icon.trend-medium-vol { color: #20c997; }
.trend-icon.trend-low-vol { color: #6c757d; }
.trend-icon.trend-unset { color: rgba(255, 255, 255, 0.3); }

.stock-code {
  color: rgba(255, 255, 255, 0.5);
  font-size: 12px;
  margin-left: 4px;
}

.text-right {
  text-align: right;
}

.positive {
  color: #dc3545;
}

.negative {
  color: #28a745;
}

.decrease-value {
  color: white;
}

/* 下跌百分比颜色：跌幅越大越绿（下跌是机会） */
.decrease-light {
  color: white;
}

.decrease-moderate {
  color: #99ff99;
}

.decrease-heavy {
  color: #66ff66;
}

.decrease-severe {
  color: #33ff33;
}

.trend-select {
  font-size: 12px;
  padding: 2px 4px;
  border-radius: 3px;
  border: 1px solid rgba(255, 255, 255, 0.3);
  background-color: rgba(0, 0, 0, 0.8);
  color: white;
  cursor: pointer;
  width: auto;
  min-width: 80px;
}

.trend-select:hover {
  border-color: rgba(255, 255, 255, 0.6);
}

.trend-up {
  color: #dc3545;
  border-color: rgba(220, 53, 69, 0.5);
}

.trend-down {
  color: #28a745;
  border-color: rgba(40, 167, 69, 0.5);
}

.trend-oscillation {
  color: #ffc107;
  border-color: rgba(255, 193, 7, 0.5);
}

.trend-pullback {
  color: #17a2b8;
  border-color: rgba(23, 162, 184, 0.5);
}

.trend-unknown {
  color: #6c757d;
  border-color: rgba(108, 117, 125, 0.5);
}

.trend-unset {
  color: rgba(255, 255, 255, 0.5);
  border-color: rgba(255, 255, 255, 0.2);
}

.trend-breakdown {
  color: #8b0000;
  border-color: rgba(139, 0, 0, 0.5);
}

.trend-high-volatility {
  color: #ff6600;
  border-color: rgba(255, 102, 0, 0.5);
}

.trend-medium-volatility {
  color: #9966ff;
  border-color: rgba(153, 102, 255, 0.5);
}

.trend-low-volatility {
  color: #00cc99;
  border-color: rgba(0, 204, 153, 0.5);
}

.grid-info {
  display: flex;
  flex-direction: column;
  gap: 2px;
  font-size: 12px;
}

.trade-amount {
  font-size: 11px;
  color: rgba(255, 255, 255, 0.6);
}

.strategy-tag {
  display: inline-block;
  padding: 2px 6px;
  background-color: rgba(78, 205, 196, 0.2);
  border-radius: 3px;
  font-size: 11px;
  margin-bottom: 2px;
}

.more-count {
  font-size: 11px;
  color: rgba(255, 255, 255, 0.5);
}

.notes-cell {
  max-width: 150px;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.actions-cell {
  display: table-cell;
  vertical-align: middle;
  width: 80px;
  min-width: 80px;
}

.action-btn {
  background: none;
  border: none;
  cursor: pointer;
  padding: 4px;
  border-radius: 4px;
  color: rgba(255, 255, 255, 0.7);
  transition: all 0.2s;
}

.action-btn:hover {
  background-color: rgba(255, 255, 255, 0.1);
  color: white;
}

.delete-btn:hover {
  color: #dc3545;
}

.edit-btn:hover {
  color: #4ecdc4;
}

.condition-btn:hover {
  color: #ffc107;
}

/* 快速下单按钮样式 */
.quick-order-cell {
  display: table-cell;
  vertical-align: middle;
  width: 80px;
  min-width: 80px;
}

.quick-info {
  display: flex;
  justify-content: center;
  align-items: baseline;
  gap: 4px;
  margin-bottom: 2px;
}

.quick-amount {
  font-size: 11px;
  color: #888;
}

.quick-pct {
  font-size: 10px;
  color: #6a6;
}

.quick-pct-input {
  width: 36px;
  padding: 1px 2px;
  font-size: 10px;
  color: #6a6;
  background: rgba(255, 255, 255, 0.08);
  border: 1px solid rgba(255, 255, 255, 0.15);
  border-radius: 3px;
  text-align: center;
  outline: none;
}

.quick-pct-input:focus {
  border-color: rgba(106, 170, 106, 0.5);
  background: rgba(255, 255, 255, 0.12);
}

.quick-pct-unit {
  font-size: 10px;
  color: #6a6;
}

.quick-btn-col {
  display: flex;
  flex-direction: column;
  gap: 2px;
}

.quick-order-cell .quick-order-btn {
  margin: 0;
}

.quick-order-btn {
  padding: 3px 6px;
  border: none;
  border-radius: 3px;
  font-size: 10px;
  cursor: pointer;
  transition: all 0.2s;
  white-space: nowrap;
}

.quick-order-btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.quick-order-btn.buy-btn {
  background-color: rgba(220, 53, 69, 0.3);
  color: #dc3545;
  border: 1px solid rgba(220, 53, 69, 0.5);
}

.quick-order-btn.buy-btn:hover:not(:disabled) {
  background-color: rgba(220, 53, 69, 0.5);
  color: white;
}

.quick-order-btn.sell-btn {
  background-color: rgba(40, 167, 69, 0.3);
  color: #28a745;
  border: 1px solid rgba(40, 167, 69, 0.5);
}

.quick-order-btn.sell-btn:hover:not(:disabled) {
  background-color: rgba(40, 167, 69, 0.5);
  color: white;
}

.quick-order-btn.both-btn {
  background-color: rgba(255, 193, 7, 0.3);
  color: #ffc107;
  border: 1px solid rgba(255, 193, 7, 0.5);
}

.quick-order-btn.both-btn:hover:not(:disabled) {
  background-color: rgba(255, 193, 7, 0.5);
  color: white;
}

/* 高级快捷下单设置 */
.advanced-settings-cell {
  padding: 4px;
}

.settings-inputs {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 2px 4px;
}

.setting-item {
  display: flex;
  align-items: center;
  gap: 2px;
}

.setting-label {
  font-size: 9px;
  color: rgba(255, 255, 255, 0.6);
  min-width: 10px;
}

.setting-input {
  width: 50px;
  padding: 1px 3px;
  font-size: 10px;
  background-color: rgba(255, 255, 255, 0.1);
  border: 1px solid rgba(255, 255, 255, 0.2);
  border-radius: 3px;
  color: white;
}

.setting-input::placeholder {
  color: rgba(255, 255, 255, 0.3);
}

.price-missing .setting-input {
  border-color: rgba(255, 193, 7, 0.6);
  background-color: rgba(255, 193, 7, 0.1);
}

.price-missing .setting-label {
  color: #ffc107;
}

.total-display {
  min-width: 40px;
}

.total-amount {
  display: inline-block;
  padding: 1px 3px;
  font-size: 10px;
  background-color: rgba(78, 205, 196, 0.1);
  border: 1px solid rgba(78, 205, 196, 0.3);
  border-radius: 3px;
  color: #4ecdc4;
  white-space: nowrap;
}

.total-amount.zero {
  color: rgba(255, 255, 255, 0.3);
  background-color: rgba(255, 255, 255, 0.05);
  border-color: rgba(255, 255, 255, 0.1);
}

/* 条件配置 */
.condition-config-cell {
  padding: 4px;
}

.config-rows {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.config-row {
  display: flex;
  align-items: center;
  gap: 4px;
}

.config-label {
  font-size: 11px;
  font-weight: bold;
  min-width: 14px;
  text-align: center;
}

.config-label.up {
  color: #ff6b6b;
}

.config-label.down {
  color: #4ecdc4;
}

.config-input {
  width: 45px;
  padding: 2px 4px;
  font-size: 10px;
  background-color: rgba(255, 255, 255, 0.1);
  border: 1px solid rgba(255, 255, 255, 0.2);
  border-radius: 3px;
  color: white;
}

.config-input::placeholder {
  color: rgba(255, 255, 255, 0.3);
  font-size: 9px;
}

/* 条件单列 */
.condition-order-cell {
  padding: 2px;
  width: 140px;
  min-width: 140px;
}

.condition-info {
  display: flex;
  justify-content: center;
  align-items: baseline;
  gap: 2px;
  margin-bottom: 1px;
}

.condition-amount {
  font-size: 9px;
  color: #888;
}

.condition-pct {
  font-size: 9px;
  color: #6a6;
}

.condition-order-btns {
  display: flex;
  flex-direction: row;
  gap: 4px;
}

.market-close-row {
  display: flex;
  flex-direction: column;
  gap: 1px;
}

.condition-group {
  display: flex;
  flex-direction: column;
  gap: 1px;
  flex: 1;
}

.condition-group-btns {
  display: flex;
  flex-direction: column;
  gap: 1px;
}

.condition-order-btn {
  padding: 2px 3px;
  font-size: 9px;
  background-color: rgba(255, 255, 255, 0.1);
  border: 1px solid rgba(255, 255, 255, 0.2);
  border-radius: 3px;
  color: white;
  cursor: pointer;
  white-space: nowrap;
}

.condition-order-btn:hover {
  background-color: rgba(255, 255, 255, 0.2);
}

.condition-order-btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.condition-order-btn.up-btn,
.condition-order-btn.amount-buy-btn,
.condition-order-btn.volume-buy-btn {
  background-color: rgba(220, 53, 69, 0.3);
  color: #dc3545;
  border: 1px solid rgba(220, 53, 69, 0.5);
}

.condition-order-btn.up-btn:hover,
.condition-order-btn.amount-buy-btn:hover,
.condition-order-btn.volume-buy-btn:hover {
  background-color: rgba(220, 53, 69, 0.5);
  color: white;
}

.condition-order-btn.down-btn,
.condition-order-btn.amount-sell-btn,
.condition-order-btn.volume-sell-btn {
  background-color: rgba(40, 167, 69, 0.3);
  color: #28a745;
  border: 1px solid rgba(40, 167, 69, 0.5);
}

.condition-order-btn.down-btn:hover,
.condition-order-btn.amount-sell-btn:hover,
.condition-order-btn.volume-sell-btn:hover {
  background-color: rgba(40, 167, 69, 0.5);
  color: white;
}

.condition-order-btn.both-btn,
.condition-order-btn.amount-both-btn,
.condition-order-btn.volume-both-btn {
  background-color: rgba(255, 193, 7, 0.3);
  color: #ffc107;
  border: 1px solid rgba(255, 193, 7, 0.5);
}

.condition-order-btn.both-btn:hover,
.condition-order-btn.amount-both-btn:hover,
.condition-order-btn.volume-both-btn:hover {
  background-color: rgba(255, 193, 7, 0.5);
  color: white;
}

/* 收市买入按钮 - 红色（买入=红） */
.condition-order-btn.market-close-btn {
  border-color: rgba(255, 100, 100, 0.4);
  background-color: rgba(255, 100, 100, 0.1);
  color: #ff6464;
}

.condition-order-btn.market-close-btn:hover:not(:disabled) {
  background-color: rgba(255, 100, 100, 0.3);
  border-color: #ff6464;
}

.condition-order-btn.market-close-btn.active {
  background-color: rgba(255, 100, 100, 0.5);
  border-color: #ff6464;
  color: white;
  font-weight: bold;
}

/* 收市卖出按钮 - 绿色（卖出=绿） */
.condition-order-btn.market-close-sell-btn {
  border-color: rgba(76, 175, 80, 0.4);
  background-color: rgba(76, 175, 80, 0.1);
  color: #4caf50;
}

.condition-order-btn.market-close-sell-btn:hover:not(:disabled) {
  background-color: rgba(76, 175, 80, 0.3);
  border-color: #4caf50;
}

.condition-order-btn.market-close-sell-btn.active {
  background-color: rgba(76, 175, 80, 0.5);
  border-color: #4caf50;
  color: white;
  font-weight: bold;
}

.quick-set-btns {
  display: flex;
  gap: 2px;
  margin-top: 2px;
  grid-column: 1 / -1;
}

.quick-set-btn {
  flex: 1;
  padding: 1px 2px;
  font-size: 9px;
  background-color: rgba(78, 205, 196, 0.3);
  border: 1px solid rgba(78, 205, 196, 0.5);
  border-radius: 3px;
  color: #4ecdc4;
  cursor: pointer;
  transition: all 0.2s;
}

.quick-set-btn:hover {
  background-color: rgba(78, 205, 196, 0.5);
  color: white;
}

/* 条件配置操作按钮 */
.condition-config-actions {
  display: flex;
  gap: 4px;
  margin-top: 2px;
  grid-column: 1 / -1;
}

.config-action-btn {
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 2px;
  padding: 2px 4px;
  font-size: 10px;
  border-radius: 3px;
  cursor: pointer;
  transition: all 0.2s;
}

.config-action-btn.save-btn {
  background-color: rgba(40, 167, 69, 0.2);
  border: 1px solid rgba(40, 167, 69, 0.5);
  color: #28a745;
}

.config-action-btn.save-btn:hover {
  background-color: rgba(40, 167, 69, 0.4);
  color: white;
}

.config-action-btn.reset-btn {
  background-color: rgba(108, 117, 125, 0.2);
  border: 1px solid rgba(108, 117, 125, 0.5);
  color: #6c757d;
  position: relative;
}

.config-action-btn.reset-btn:hover {
  background-color: rgba(108, 117, 125, 0.4);
  color: white;
}

/* 有自定义配置时的样式 */
.config-action-btn.reset-btn.has-custom-config {
  background-color: rgba(255, 193, 7, 0.2);
  border-color: rgba(255, 193, 7, 0.6);
  color: #ffc107;
}

.config-action-btn.reset-btn.has-custom-config:hover {
  background-color: rgba(255, 193, 7, 0.4);
  color: white;
}

/* 自定义配置指示器 */
.config-indicator {
  position: absolute;
  top: -2px;
  right: -2px;
  width: 8px;
  height: 8px;
  background-color: #ffc107;
  border-radius: 50%;
  border: 1px solid rgba(0, 0, 0, 0.3);
}

/* 高级快捷下单 */
.advanced-order-cell {
  padding: 4px;
}

.advanced-order-row {
  display: flex;
  gap: 4px;
  margin-bottom: 4px;
}

.advanced-order-row:last-child {
  margin-bottom: 0;
}

.advanced-order-btn {
  flex: 1;
  padding: 4px 6px;
  font-size: 10px;
  border: none;
  border-radius: 3px;
  cursor: pointer;
  transition: all 0.2s;
  background-color: rgba(255, 255, 255, 0.1);
  color: white;
}

.advanced-order-btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.advanced-order-btn.amount-buy-btn {
  background-color: rgba(255, 107, 107, 0.3);
}

.advanced-order-btn.amount-buy-btn:hover:not(:disabled) {
  background-color: rgba(255, 107, 107, 0.5);
}

.advanced-order-btn.amount-sell-btn {
  background-color: rgba(78, 205, 196, 0.3);
}

.advanced-order-btn.amount-sell-btn:hover:not(:disabled) {
  background-color: rgba(78, 205, 196, 0.5);
}

/* 策略类型列 */
.strategy-type-cell {
  width: 80px;
  min-width: 80px;
}

.strategy-type-wrapper {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 2px;
}

.strategy-btn-row {
  display: flex;
  gap: 2px;
}

.strategy-type-badge {
  display: inline-block;
  padding: 2px 6px;
  border-radius: 3px;
  font-size: 11px;
  font-weight: 500;
  white-space: nowrap;
}

.strategy-type-badge.default {
  background-color: rgba(255, 255, 255, 0.15);
  color: rgba(255, 255, 255, 0.8);
}

.strategy-type-badge.manual {
  background-color: rgba(78, 205, 196, 0.3);
  color: #4ecdc4;
  border: 1px solid rgba(78, 205, 196, 0.5);
}

.strategy-type-badge.trend-up {
  background-color: rgba(220, 53, 69, 0.3);
  color: #dc3545;
}

.strategy-type-badge.trend-down {
  background-color: rgba(40, 167, 69, 0.3);
  color: #28a745;
}

.strategy-type-badge.breakdown {
  background-color: rgba(108, 117, 125, 0.3);
  color: #6c757d;
}

.strategy-type-badge.oscillation {
  background-color: rgba(255, 193, 7, 0.3);
  color: #ffc107;
}

.strategy-type-badge.pullback {
  background-color: rgba(111, 66, 193, 0.3);
  color: #6f42c1;
}

.strategy-type-badge.high-vol {
  background-color: rgba(253, 126, 20, 0.3);
  color: #fd7e14;
}

.strategy-type-badge.medium-vol {
  background-color: rgba(32, 201, 151, 0.3);
  color: #20c997;
}

.strategy-type-badge.low-vol {
  background-color: rgba(13, 202, 240, 0.3);
  color: #0dcaf0;
}

.manual-indicator {
  font-size: 12px;
  cursor: help;
}

.execute-strategy-btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 2px;
  height: 20px;
  padding: 0 4px;
  border: 1px solid rgba(78, 205, 196, 0.4);
  border-radius: 3px;
  background-color: rgba(78, 205, 196, 0.1);
  color: #4ecdc4;
  cursor: pointer;
  transition: all 0.2s;
  flex-shrink: 0;
  font-size: 10px;
  white-space: nowrap;
}

.execute-strategy-btn .btn-amount {
  font-size: 9px;
  color: rgba(255, 255, 255, 0.7);
}

.execute-strategy-btn:hover {
  background-color: rgba(78, 205, 196, 0.3);
  border-color: #4ecdc4;
}

.execute-strategy-btn.amount-btn {
  border-color: rgba(255, 165, 0, 0.4);
  background-color: rgba(255, 165, 0, 0.1);
  color: #ffa500;
}

.execute-strategy-btn.amount-btn:hover {
  background-color: rgba(255, 165, 0, 0.3);
  border-color: #ffa500;
}

/* 自动上涨条件单按钮 - 红色 */
.execute-strategy-btn.buy-only-btn {
  border-color: rgba(255, 100, 100, 0.4);
  background-color: rgba(255, 100, 100, 0.1);
  color: #ff6464;
}

.execute-strategy-btn.buy-only-btn:hover {
  background-color: rgba(255, 100, 100, 0.3);
  border-color: #ff6464;
}

/* 自动上涨条件单按钮（按额）- 深红色 */
.execute-strategy-btn.buy-only-amount-btn {
  border-color: rgba(200, 50, 50, 0.4);
  background-color: rgba(200, 50, 50, 0.1);
  color: #c83232;
}

.execute-strategy-btn.buy-only-amount-btn:hover {
  background-color: rgba(200, 50, 50, 0.3);
  border-color: #c83232;
}

/* 自动下跌条件单按钮 - 绿色 */
.execute-strategy-btn.sell-only-btn {
  border-color: rgba(76, 175, 80, 0.4);
  background-color: rgba(76, 175, 80, 0.1);
  color: #4caf50;
}

.execute-strategy-btn.sell-only-btn:hover {
  background-color: rgba(76, 175, 80, 0.3);
  border-color: #4caf50;
}

/* 自动下跌条件单按钮（按额）- 深绿色 */
.execute-strategy-btn.sell-only-amount-btn {
  border-color: rgba(50, 150, 50, 0.4);
  background-color: rgba(50, 150, 50, 0.1);
  color: #329632;
}

.execute-strategy-btn.sell-only-amount-btn:hover {
  background-color: rgba(50, 150, 50, 0.3);
  border-color: #329632;
}

.execute-strategy-btn svg {
  width: 10px;
  height: 10px;
}

/* 策略选择器 */
.strategy-select {
  padding: 4px 8px;
  border: 1px solid rgba(255, 255, 255, 0.2);
  border-radius: 4px;
  background-color: rgba(0, 0, 0, 0.3);
  color: rgba(255, 255, 255, 0.9);
  font-size: 12px;
  cursor: pointer;
  min-width: 120px;
  max-width: 160px;
}

.strategy-select:focus {
  outline: none;
  border-color: rgba(78, 205, 196, 0.5);
}

.strategy-select option {
  background-color: #2c3e50;
  color: rgba(255, 255, 255, 0.9);
}

.strategy-select.manual-selected {
  border-color: rgba(78, 205, 196, 0.5);
  background-color: rgba(78, 205, 196, 0.1);
}

/* 买卖建议列 */
.stock-analysis-cell {
  max-width: 150px;
  padding: 8px 6px;
}

.stock-analysis-content {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.stock-analysis-action {
  display: inline-block;
  padding: 2px 8px;
  border-radius: 4px;
  font-size: 12px;
  font-weight: 600;
  text-align: center;
  white-space: nowrap;
}

/* 不同建议的颜色 */
.action-买入 {
  background-color: rgba(255, 100, 100, 0.2);
  color: #ff6464;
  border: 1px solid rgba(255, 100, 100, 0.4);
}

.action-买入关注 {
  background-color: rgba(255, 150, 100, 0.2);
  color: #ff9664;
  border: 1px solid rgba(255, 150, 100, 0.4);
}

.action-分批买入 {
  background-color: rgba(255, 180, 100, 0.2);
  color: #ffb464;
  border: 1px solid rgba(255, 180, 100, 0.4);
}

.action-持有 {
  background-color: rgba(100, 200, 255, 0.2);
  color: #64c8ff;
  border: 1px solid rgba(100, 200, 255, 0.4);
}

.action-观望 {
  background-color: rgba(150, 150, 150, 0.2);
  color: #969696;
  border: 1px solid rgba(150, 150, 150, 0.4);
}

.action-不追高 {
  background-color: rgba(180, 160, 120, 0.2);
  color: #b4a078;
  border: 1px solid rgba(180, 160, 120, 0.4);
}

.action-减仓 {
  background-color: rgba(255, 200, 100, 0.2);
  color: #ffc864;
  border: 1px solid rgba(255, 200, 100, 0.4);
}

.action-回避 {
  background-color: rgba(255, 120, 80, 0.2);
  color: #ff7850;
  border: 1px solid rgba(255, 120, 80, 0.4);
}

.action-卖出 {
  background-color: rgba(76, 175, 80, 0.2);
  color: #4caf50;
  border: 1px solid rgba(76, 175, 80, 0.4);
}

.stock-analysis-reason {
  font-size: 11px;
  color: rgba(255, 255, 255, 0.6);
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
  max-width: 140px;
}

.stock-analysis-time {
  font-size: 10px;
  color: rgba(255, 255, 255, 0.4);
}

.stock-analysis-empty {
  color: rgba(255, 255, 255, 0.3);
}

/* ADX 趋势强度列 */
.adx-cell {
  padding: 8px 6px;
  text-align: center;
  position: relative;
}

.adx-content {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 2px;
  cursor: pointer;
}

.adx-value {
  font-weight: bold;
  font-size: 13px;
}

.adx-hint {
  font-size: 11px;
  line-height: 1;
}

.adx-empty {
  color: rgba(255, 255, 255, 0.3);
}

/* ADX 分级配色 */
.adx-none { color: rgba(255, 255, 255, 0.3); }
.adx-oscillation { color: #ffc107; }
.adx-emerging { color: #17a2b8; }
.adx-strong { color: #28a745; }
.adx-extreme { color: #dc3545; }

.adx-tip {
  max-width: 220px;
  white-space: normal;
  text-align: center;
  line-height: 1.4;
}

@media (max-width: 768px) {
  .advanced-settings-cell {
    padding: 2px;
  }
  
  .setting-input {
    width: 50px;
    font-size: 10px;
    padding: 2px;
  }
  
  .setting-label {
    font-size: 9px;
  }
  
  .advanced-order-cell {
    padding: 2px;
    min-width: 100px;
  }
  
  .advanced-order-row {
    gap: 2px;
    margin-bottom: 2px;
  }
  
  .advanced-order-btn {
    font-size: 8px;
    padding: 2px 3px;
    min-width: 0;
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
  }

  .stock-code {
    display: none;
  }
}

/* 按钮点击计数 */
.btn-count {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-width: 16px;
  height: 16px;
  padding: 0 3px;
  margin-left: 3px;
  font-size: 9px;
  font-weight: bold;
  background-color: rgba(255, 165, 0, 0.3);
  color: #ffa500;
  border-radius: 8px;
  line-height: 1;
}

.quick-order-btn .btn-count {
  background-color: rgba(255, 165, 0, 0.3);
  color: #ffa500;
}

.condition-order-btn .btn-count {
  background-color: rgba(255, 165, 0, 0.3);
  color: #ffa500;
}

/* ========== 持仓倾向列 ========== */
.position-bias-cell {
  padding: 6px 10px;
  border-bottom: 1px solid rgba(255, 255, 255, 0.1);
  white-space: nowrap;
}

.bias-buttons {
  display: flex;
  gap: 4px;
}

.bias-btn {
  padding: 2px 6px;
  font-size: 11px;
  border-radius: 3px;
  border: 1px solid rgba(255, 255, 255, 0.25);
  background: rgba(255, 255, 255, 0.06);
  color: rgba(255, 255, 255, 0.7);
  cursor: pointer;
  line-height: 1.4;
  transition: all 0.15s ease;
}

.bias-btn:hover {
  background: rgba(255, 255, 255, 0.15);
}

.bias-btn.active.bias-increase {
  background: #e74c3c;
  border-color: #e74c3c;
  color: #fff;
}

.bias-btn.active.bias-decrease {
  background: #28a745;
  border-color: #28a745;
  color: #fff;
}

.bias-btn.active.bias-neutral {
  background: #7f8c8d;
  border-color: #7f8c8d;
  color: #fff;
}

.bias-elapsed {
  margin-top: 3px;
  font-size: 10px;
  color: rgba(255, 255, 255, 0.45);
}

.bias-elapsed.bias-fresh {
  color: #2ecc71;
}

.bias-elapsed.bias-aging {
  color: #f39c12;
}

.bias-elapsed.bias-stale {
  color: #95a5a6;
}

.bias-elapsed.bias-unset {
  color: rgba(255, 255, 255, 0.35);
}
</style>
